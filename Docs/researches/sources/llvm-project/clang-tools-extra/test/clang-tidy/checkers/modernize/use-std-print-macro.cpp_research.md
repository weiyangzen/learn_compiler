# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print-macro.cpp

## Purpose
This focused test verifies `modernize-use-std-print` can rewrite a `printf` call used as a macro argument.

## Important APIs/Data Structures
The file includes `<cstdio>`, defines `WRAP_MSG(msg)`, and calls `printf` inside `WRAP_MSG`.

## Control Flow
The C++23-or-later run should insert `<print>` and rewrite the call to `std::print` while preserving the surrounding macro invocation.

## Dependencies
It depends on macro argument source ranges, default printf matching, C++23 print APIs, and include insertion.

## Integration Points
The test isolates safe macro-argument replacement for the print modernization check.

## Risks
The fixer could select a replacement range that removes `WRAP_MSG`, fail to add `<print>`, or avoid a safe rewrite merely because a macro is present.

## Test/Build Signals
Passing requires `#include <print>` and `WRAP_MSG(std::print("value {}", n));`.
