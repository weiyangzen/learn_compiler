# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/inconsistent-ifelse-braces-attributes.cpp

## Purpose
This C++20 test verifies `readability-inconsistent-ifelse-braces` when `if` or `else` branches carry statement attributes such as `[[likely]]` and `[[unlikely]]`.

## Important APIs/Data Structures
The file defines functions `f` and `g` with `if`/`else` statements using standard C++ attributes before braced and unbraced statements.

## Control Flow
`f` contains positive cases where one branch is braced and the paired branch is an attributed single statement requiring braces. `g` contains negative cases with already consistent bracing or both branches unbraced.

## Dependencies
The test depends on `%check_clang_tidy` and C++20-or-later mode for standard attributes on statements.

## Integration Points
It integrates the checker's source rewriting with attribute-preserving insertion of braces around branch statements.

## Risks
Brace insertion around attributes can easily place `{` before or after the attribute incorrectly. The fix must preserve valid syntax such as `if (b) [[likely]] { return; }`.

## Test/Build Signals
`CHECK-MESSAGES` verifies warnings on inconsistent branches. `CHECK-FIXES` uses escaped bracket patterns to confirm attributes remain attached to the correct statement.
