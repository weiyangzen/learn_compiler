# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/concat-nested-namespaces.cpp

## Purpose
This test verifies `modernize-concat-nested-namespaces` fix-its that collapse nested namespace declarations into C++17 nested namespace syntax, including C++20 inline namespace syntax.

## Important APIs/Data Structures
- Two RUN lines exercise C++17 and C++20-or-later modes with `-check-header` for an input header.
- Namespace fixtures cover ordinary namespaces, inline namespaces, anonymous namespaces, attributes, already-concatenated namespaces, macros, pragmas, and comments.
- `CHECK-MESSAGES-NORMAL`, `CHECK-FIXES-NORMAL`, and `CHECK-FIXES-CPP20` distinguish standard-dependent output.

## Control Flow
The source creates many namespace nesting patterns and validates which outer namespace declaration should receive a diagnostic. Fix checks assert the combined namespace spelling and closing-comment behavior, including preservation of macro definitions and pragmas that sit between namespace levels.

## Dependencies
The test includes `modernize-concat-nested-namespaces.h` from `Inputs/concat-nested-namespaces`. It depends on C++17 nested namespace support and C++20 inline nested namespace support for the second RUN.

## Integration Points
This file integrates the check with header processing, namespace AST traversal, source rewriting, preprocessor ranges, close-comment maintenance, and language-standard feature gating. The `main` function references selected namespaces to keep entities meaningful.

## Risks
Fix-it risk is high around comments, attributes, anonymous namespaces, inline namespaces, and preprocessor directives. A bad rewrite could move macros/pragmas, alter close comments, or generate C++20-only syntax in C++17 mode.

## Test/Build Signals
The RUN lines use `%check_clang_tidy` with `-std=c++17` and `-std=c++20-or-later`, plus `-check-header`. Passing requires all normal and C++20-specific warnings and fix-it lines to match.
