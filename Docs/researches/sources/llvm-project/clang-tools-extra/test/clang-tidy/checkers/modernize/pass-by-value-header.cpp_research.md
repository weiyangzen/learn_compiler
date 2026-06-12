# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/pass-by-value-header.cpp

## Purpose
This test verifies `modernize-pass-by-value` diagnostics and fixes inside a checked header file.

## Important APIs/Data Structures
- RUN uses `-check-header %S/Inputs/pass-by-value/header.h` and compiles with `-std=c++11`.
- The main file only includes `header.h`; the substantive constructors live in the checked header.

## Control Flow
clang-tidy processes the main file and the explicitly checked header. The check should diagnose constructor parameters in the header that can be passed by value and moved into members.

## Dependencies
It depends on `Inputs/pass-by-value/header.h`, C++11 move semantics, and clang-tidy header checking.

## Integration Points
This integrates pass-by-value with `-check-header` filtering and header fix generation.

## Risks
Header diagnostics can be skipped if filtering is wrong, or fixes can be emitted in headers unintentionally without explicit checking.

## Test/Build Signals
The RUN line passes if the expected header diagnostics and fixes from `header.h` are produced through the clang-tidy harness.
