# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/capturing-this-in-member-variable.cpp

## Purpose
This file tests `bugprone-capturing-this-in-member-variable`, which warns when a lambda or bind expression captures `this` and is stored in a member that may outlive the original object identity after copying or moving.

## Important APIs/Data Structures
The fixture provides minimal `std::function`, `std::bind`, custom `Fn`, and custom `Bind` declarations. Structs model member initializer lists, in-class member initializers, init-capture, deleted/defaulted copy and move operations, inherited special-member restrictions, and custom wrapper types.

## Control Flow
Each struct is a self-contained construction scenario. Positive cases capture `this` into configured function-wrapper members; negative cases avoid capturing `this` or make copying and moving unavailable.

## Dependencies
The test is standalone apart from `%check_clang_tidy`. It passes check options for `FunctionWrapperTypes` and `BindFunctions` so custom names are recognized.

## Integration Points
It exercises constructor initializer analysis, field initializer analysis, lambda capture inspection, bind-call matching, and copy/move capability checks across bases and members.

## Risks
The warning depends on precise special-member semantics. Regressions can create false positives for immovable types or miss custom wrapper/bind names.

## Test/Build Signals
The `RUN` line uses C++11-or-later mode and configured wrapper/bind lists. Expected diagnostics include both the capture warning and a note pointing to the member that stores captured `this`.
