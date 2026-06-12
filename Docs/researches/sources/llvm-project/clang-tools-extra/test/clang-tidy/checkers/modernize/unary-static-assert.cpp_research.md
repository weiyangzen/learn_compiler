# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/unary-static-assert.cpp

## Purpose
This file tests `modernize-unary-static-assert`, which removes an empty message string from `static_assert` in C++17-or-later.

## Important APIs/Data Structures
The relevant constructs are `static_assert(condition, "")`, macro-provided assertions, a macro-provided message `MSG`, non-empty message strings, unary `static_assert`, and an invalid-looking assertion on a string literal.

## Control Flow
The checker runs in C++17-or-later mode. It emits one diagnostic for the direct empty-string message and verifies the fix removes the comma and string. Macro and non-empty-message examples document cases that should remain unchanged.

## Dependencies
The file is self-contained and relies on C++17 support for unary `static_assert`. No headers are required.

## Integration Points
It connects literal message analysis with fix-it generation and macro-boundary behavior. It also verifies that already-unary assertions and non-empty message assertions are not touched.

## Risks
The checker could remove a macro argument incorrectly, alter a non-empty message, or produce awkward spacing when deleting `, ""`. It must also avoid triggering in language modes where unary static assertions are unavailable.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++17-or-later %s modernize-unary-static-assert %t`. Passing requires the warning and fix for the direct empty-string assertion only.
