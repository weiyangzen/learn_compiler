# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-default-member-init.cpp

## Purpose
This is the main regression suite for `modernize-use-default-member-init`. It verifies migration from constructor member initializer lists to in-class default member initializers and removal of redundant constructor initializers when a member already has an equivalent default.

## Important APIs/Data Structures
The fixtures cover scalar members, pointers, enums, strings, anonymous structs/unions, arrays, templates, base classes, bit-fields, default arguments, function try blocks, macros, C-style/static/functional casts, arithmetic expressions, constexpr/static references, and regression namespaces PR63285, PR122480, GH156295, and GH160394.

## Control Flow
The checker runs in C++11, C++14, and C++17 with exceptions enabled. The early section creates new brace-style default member initializers; the middle section removes redundant initializers from constructors where equivalent defaults already exist; the later sections cover function try blocks, arrays, expression preservation, casts, arithmetic, and non-fixable dependent expressions.

## Dependencies
The file is self-contained and uses C++11 member initializer syntax, exceptions for the function-try-block case, and some GNU-style `_Complex` scalar spelling. It depends on semantic equivalence checks between constructor initializers and default member initializers.

## Integration Points
It integrates constructor initializer removal, field declaration rewriting, redundancy detection, macro suppression by default, exception syntax, array initializer handling, expression source preservation, and language-standard support. It is the central integration test for this checker.

## Risks
Moving initialization into a default member initializer can change behavior if constructors differ, if initialization is dependent, if base/member ordering matters, or if the expression is not semantically identical. Redundancy removal also risks deleting intentional constructor-specific initialization.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++11,c++14,c++17 %s modernize-use-default-member-init %t -- -- -fexceptions`. Passing requires warnings and exact brace-style fixes across all supported standard modes.
