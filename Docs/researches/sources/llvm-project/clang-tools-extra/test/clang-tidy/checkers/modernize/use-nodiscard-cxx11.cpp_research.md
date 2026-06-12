# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nodiscard-cxx11.cpp

## Purpose
This test checks `modernize-use-nodiscard` using the C++11-compatible GNU-style `__attribute__((warn_unused_result))` replacement.

## Important APIs/Data Structures
`Foo` supplies four simple const member functions returning `bool`, with parameter forms that the check considers safe to mark as must-use.

## Control Flow
The harness runs the check with `ReplacementString: '__attribute__((warn_unused_result))'`. Diagnostics and fixes must use that exact configured spelling.

## Dependencies
It depends on clang-tidy configuration parsing and Clang support for GNU attributes in C++ declarations.

## Integration Points
The test exercises option-driven replacement selection for projects that cannot use C++17 `[[nodiscard]]`.

## Risks
Attribute placement is sensitive: inserted too late or after the return type would be invalid or inconsistent. The test also guards message text against stale default spelling.

## Test/Build Signals
Passing requires all four declarations to receive the configured GNU attribute in the checked fixes.
