# Research: sources/llvm-project/libcxx/test/selftest/file_dependencies/absolute-and-relative-paths.sh.cpp

## Purpose
Validates libc++ lit `FILE_DEPENDENCIES` handling, including source-path substitutions and copying declared files into `%{temp}` before shell commands run.

## Important APIs/Data Structures
- Uses `FILE_DEPENDENCIES` directives with `%S`, `%s`, or relative paths, then shell `test -e` checks the expected copied filename.

## Control Flow
- Lit expands dependency directives, stages the files in the per-test temp directory, and executes RUN lines that assert the files exist.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Covers dependency staging used by shell and generated libc++ tests.

## Risks
- Path normalization, substitution expansion, remote execution staging, or duplicate basenames could make files disappear or land under unexpected names.

## Test/Build Signals
- Observed lit directives: RUN: test -e %{temp}/a.txt; test -e %{temp}/b.txt | FILE_DEPENDENCIES: %S/a.txt; dir/b.txt.
- Passing or expected-failing lit status is the primary build signal for this selftest.
