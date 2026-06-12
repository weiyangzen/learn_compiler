# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-preprocessor.h

## Purpose
Companion header for `redundant-preprocessor.cpp`, providing an included declaration guarded by preprocessor conditions for include-boundary coverage.

## Important APIs/Data Structures
Contains a simple `void f();` declaration inside the header's preprocessor context. There are no standalone RUN directives.

## Control Flow
The header is pulled in by `redundant-preprocessor.cpp` through `#include "redundant-preprocessor.h"`; its content contributes to the preprocessor state tested by the source file.

## Dependencies
Depends on being included with `-I %S` from the main test. It is not intended to run independently.

## Integration Points
Integrates as a fixture dependency for the redundant-preprocessor lit test and exercises how the check behaves across included files.

## Risks
Changes to this header can alter diagnostics in the parent test. Because it lacks its own RUN line, failures surface through the including `.cpp` file.

## Test/Build Signals
Build/test signal is indirect: the header is validated when `redundant-preprocessor.cpp` passes.
