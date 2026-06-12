# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-ms.cpp

## Purpose
This test validates `modernize-use-override` around Microsoft `__declspec(dllexport)` attributes.

## Important APIs/Data Structures
The file defines `EXPORT` as `__declspec(dllexport)`, uses it on virtual methods and classes, and checks derived overrides.

## Control Flow
The check runs with `-fms-extensions`. It should remove `virtual` and insert `override` while preserving `EXPORT` placement.

## Dependencies
It depends on Clang MS extension parsing, attribute source ranges, and override analysis.

## Integration Points
The test connects override fix-it generation with declaration attributes in both method-level and class-level export cases.

## Risks
Incorrect token removal could drop `EXPORT` or place `override` before an attribute in invalid syntax.

## Test/Build Signals
Passing requires fixes such as `EXPORT void a() override;` and `void a() override;`.
