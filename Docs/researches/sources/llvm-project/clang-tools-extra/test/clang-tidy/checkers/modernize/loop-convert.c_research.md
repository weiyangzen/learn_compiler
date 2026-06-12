# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert.c

## Purpose
This C-language test ensures `modernize-loop-convert` emits no diagnostics for C code, even when it contains an index loop that would look convertible in C++.

## Important APIs/Data Structures
- RUN invokes `clang-tidy %s -checks=-*,modernize-loop-convert -- -std=c11 | count 0`.
- `arr[6]` and `f(void)` provide a simple C loop fixture.

## Control Flow
The file declares a C array and loops over it. The check should be disabled or inapplicable in C mode, producing zero output.

## Dependencies
No headers are used. The test depends on clang-tidy language mode `-std=c11` and the `count 0` lit helper.

## Integration Points
This integrates loop-convert with language gating so C++-only modernization checks do not fire in C translation units.

## Risks
A false positive in C mode would suggest invalid C++ range-for syntax and break C projects using clang-tidy.

## Test/Build Signals
The pipeline to `count 0` is the signal: any clang-tidy output causes the test to fail.
