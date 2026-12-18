# Minishell

A Unix shell written in C for the 42 Network. It reads interactive commands,
expands variables, builds pipelines, applies redirections and runs built-ins
or external programs.

## Build and run

Install a C compiler, Make and the GNU Readline development headers and
library. The Makefile references an older Homebrew location. On macOS,
point the compiler and linker to your installed Readline prefix:

```sh
brew install readline
readline_prefix=$(brew --prefix readline)
CPATH="$readline_prefix/include" LIBRARY_PATH="$readline_prefix/lib" make
./minishell
```

On Debian or Ubuntu systems with standard system paths, install
`build-essential` and `libreadline-dev`, then run `make` and `./minishell`.
The existing build enables AddressSanitizer and treats compiler warnings
as errors. If current Clang rejects the older sources on warnings, keep
AddressSanitizer and build with
`make FLAGS='-Wall -Wextra -g -fsanitize=address'`, retaining the Readline
paths above.

If the sanitizer-enabled binary hangs on your host, a local debug build
with `make -B FLAGS='-Wall -Wextra -g'` is another way to try the shell.
Use the same Readline include and library settings.

## Try a pipeline

At the shell prompt, run:

```sh
echo hello | tr a-z A-Z
echo "$HOME"
exit
```

The first command prints `HELLO`. Other supported operations include
input and output redirection, append redirection, heredocs and built-ins
such as `cd`, `pwd`, `export`, `unset` and `env`.

## Architecture

```mermaid
flowchart LR
    LINE["Readline input"] --> LEX["Lexer and syntax checks"]
    LEX --> EXPAND["Variable and quote handling"]
    EXPAND --> PARSE["Command and redirection parsing"]
    PARSE --> RUN["Built-ins and process execution"]
    RUN --> WAIT["Exit status and prompt"]
```

The C code is organized into `lexing/`, `syntax_error/`, `parcer/`,
`expanding/`, `builtins/` and `execution/`. The local `libft/` supplies
shared utility functions.

Pipeline execution connects child processes with file descriptors, while
built-ins that change shell state need access to the shell's own environment.
The lexer and expansion code handle quoting and variable substitution before
arguments are passed to a command. This is a coursework implementation of
a subset of interactive shell behavior.
