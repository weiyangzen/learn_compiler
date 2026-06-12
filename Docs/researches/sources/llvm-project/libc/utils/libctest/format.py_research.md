# Research: sources/llvm-project/libc/utils/libctest/format.py

## Purpose
Defines the `LibcTest` lit test format used to run LLVM libc executable tests with optional loader execution.

## Important APIs/Data Structures
- Classes: `LibcTest`.
- Functions: None visible in this file.
- Module dependencies/imports: `os`, `shlex`, `sys`, `lit.formats`, `lit.Test`, `lit.util`.

## Control Flow
`LibcTest` subclasses `lit.formats.ExecutableTest`, resolves test paths, handles unsupported suffixes/exec-root checks, builds command lines with optional loader substitution, and reports lit `PASS`, `FAIL`, or `UNRESOLVED` results.

## Dependencies
- Python imports: `os`, `shlex`, `sys`, `lit.formats`, `lit.Test`, `lit.util`.

## Integration Points
- Integrates with LLVM lit configuration as a custom test format for libc tests.

## Risks
Command construction uses lit substitutions and shell quoting, so config changes can affect execution semantics. Loader mode adds another layer where path or environment mismatches can hide test failures.

## Test/Build Signals
- Signal is lit successfully discovering and running libc executable tests through this custom format, including optional loader paths.
