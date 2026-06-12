# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nullptr-basic.cpp

## Purpose
This baseline test exercises `modernize-use-nullptr` on common C++ null pointer constants outside heavy macro cases.

## Important APIs/Data Structures
Fixtures include pointer assignments, default arguments, member pointers, function calls, pointer returns, parenthesized expressions, explicit casts, constructor overloads, and a global integer `g_null` used as a negative case.

## Control Flow
The test runs `%check_clang_tidy` with delayed template parsing disabled. `CHECK-MESSAGES` marks each null pointer conversion, and `CHECK-FIXES` verifies replacement with `nullptr` while integer uses remain unchanged.

## Dependencies
It depends on `<cstddef>` for `NULL`, C++ pointer and member-pointer typing, Clang cast classification, and the clang-tidy/FileCheck harness.

## Integration Points
This file integrates the check with assignments, initializers, calls, returns, casts, default parameters, macro-spelled `return`, and overload-sensitive contexts.

## Risks
The check must not replace integer zero uses, named integer constants, or cases where replacing a cast changes overload resolution. Nested casts and parentheses are formatting-sensitive.

## Test/Build Signals
Passing requires all intended `nullptr` diagnostics and exact rewrites, while integer variables and non-pointer APIs remain unchanged.
