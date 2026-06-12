# Research: sources/llvm-project/libcxx/test/selftest/splitfile.sh.cpp

## Purpose
Validates shell-driven libc++ `.sh.cpp` behavior, including RUN command success/failure, substitutions, Werror, split-file, stdin piping, shell builtin escaping, temp directory setup, or remote executor path rewriting.

## Important APIs/Data Structures
- Uses lit RUN substitutions such as `%{build}`, `%{run}`, `%{exec}`, `%{cxx}`, `%{compile_flags}`, `%t.exe`, `%{temp}`, plus small C++ programs where the command needs a compiled executable.

## Control Flow
- Lit executes the RUN lines in order. Some files compile and run a program, some inspect files or command text, and negative cases use XFAIL or shell negation to confirm failure is detected.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Covers command execution behavior shared by many libc++ tests, including local and remote executors.

## Risks
- Shell quoting, remote path substitution, stdin forwarding, temp-directory creation, and POSIX utility availability can affect these tests independently of library code.

## Test/Build Signals
- Observed lit directives: REQUIRES: has-splitfile | RUN: split-file %s %{temp}; grep 'int main' %{temp}/main.cpp; grep 'return 0' %{temp}/main.cpp; not grep -c 'Pre-delimiter' %{temp}/main.cpp; not grep -c 'foo' %{temp}/main.cpp; not grep -c '//---' %{temp}/main.cpp; grep foo %{temp}/input.txt; grep bar %{temp}/input.txt; not grep -c 'Pre-delimiter' %{temp}/input.txt; not grep -c 'int main' %{temp}/input.txt; not grep -c '//---' %{temp}/input.txt.
- Passing or expected-failing lit status is the primary build signal for this selftest.
