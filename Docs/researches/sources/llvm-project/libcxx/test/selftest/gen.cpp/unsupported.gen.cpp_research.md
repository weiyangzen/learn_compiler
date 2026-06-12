# Research: sources/llvm-project/libcxx/test/selftest/gen.cpp/unsupported.gen.cpp

## Purpose
Exercises libc++ `.gen.cpp` generated-test handling for zero, one, multiple, or unsupported generated outputs depending on the file.

## Important APIs/Data Structures
- Uses generator RUN lines that emit `//--- name.cpp` split markers, or `UNSUPPORTED`/`REQUIRES` markers for the unsupported case.

## Control Flow
- Lit executes the generator command unless unsupported, parses emitted split markers, and turns them into concrete generated tests.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Covers the generated-test front end before normal compile/link/run suffix handling takes over.

## Risks
- Marker parsing or unsupported-feature ordering bugs could produce missing tests, extra tests, or execution of commands that should be skipped.

## Test/Build Signals
- Observed lit directives: UNSUPPORTED: c++03 | REQUIRES: c++03 | RUN: something-definitely-invalid.
- Passing or expected-failing lit status is the primary build signal for this selftest.
