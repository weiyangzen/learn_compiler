# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/macro-to-enum.cpp

## Purpose
This is the main C++ regression test for `modernize-macro-to-enum`. It verifies detection, grouping, diagnostics, and fix-its for integral constant macros that can be replaced with anonymous enums.

## Important APIs/Data Structures
- RUN uses `%check_clang_tidy -std=c++14-or-later` with `-I%S/Inputs/macro-to-enum` and `-fno-delayed-template-parsing`.
- Macro groups cover literal expressions, color constants, comments, multiline comments, `#undef` boundaries, signed values, bitwise negation, numeric bases, suffixes, parenthesized expressions, comma expressions, and conditional-use exclusions.
- `CHECK-MESSAGES` validates both group-level and per-macro warnings; `CHECK-FIXES` validates enum output and comment preservation.

## Control Flow
The file is organized into macro groups. Eligible adjacent integral constants are replaced with anonymous enum declarations, while macros inside conditional compilation, referenced by `#if`/`#ifdef`, or invalidated by `#undef` are skipped. The check must track preprocessor state before deciding group boundaries.

## Dependencies
It includes `modernize-macro-to-enum.h` from the local input directory and requires C++14 for binary literals. No broad project context is needed.

## Integration Points
This test integrates the check with preprocessor callbacks, macro expansion text preservation, conditional directive analysis, comment retention, numeric literal parsing, and fix-it grouping.

## Risks
Risks include converting macros used in conditional compilation, losing comments or whitespace, grouping across `#undef`, mishandling parenthesized expressions, or producing enum values that do not preserve literal spelling.

## Test/Build Signals
The RUN line passes if the expected macro groups produce warnings and enum fixes while excluded macro definitions remain untouched.
