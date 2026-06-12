# Research: sources/llvm-project/libcxx/test/selftest/remote-substitutions.sh.cpp

## Purpose
Validates shell-driven libc++ `.sh.cpp` behavior, including RUN command success/failure, substitutions, Werror, split-file, stdin piping, shell builtin escaping, temp directory setup, or remote executor path rewriting.

## Important APIs/Data Structures
- Uses lit RUN substitutions such as `%{build}`, `%{run}`, `%{exec}`, `%{cxx}`, `%{compile_flags}`, `%t.exe`, `%{temp}`, plus small C++ programs where the command needs a compiled executable.

## Control Flow
- Lit executes the RUN lines in order. Some files compile and run a program, some inspect files or command text, and negative cases use XFAIL or shell negation to confirm failure is detected.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.
- Source includes: <cassert>, <cstdlib>.

## Integration Points
- Covers command execution behavior shared by many libc++ tests, including local and remote executors.

## Risks
- Shell quoting, remote path substitution, stdin forwarding, temp-directory creation, and POSIX utility availability can affect these tests independently of library code.

## Test/Build Signals
- Observed lit directives: UNSUPPORTED: executor-has-no-bash | XFAIL: LIBCXX-FREEBSD-FIXME | RUN: %{cxx} %s %{flags} %{compile_flags} %{link_flags} -o %t.exe; %{exec} %t.exe 0; %{exec} bash -c '! %t.exe 1'.
- Passing or expected-failing lit status is the primary build signal for this selftest.
