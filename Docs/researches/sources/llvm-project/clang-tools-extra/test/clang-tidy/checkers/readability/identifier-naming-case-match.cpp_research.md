# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-case-match.cpp

## Purpose
This test validates case-style matching for `readability-identifier-naming`, especially Camel/Snake hybrids and acronym-heavy class names.

## Important APIs/Data Structures
The configuration sets `ClassCase: Camel_Snake_Case`, `StructCase`, and related type naming rules. Fixtures include names like `XML_Parser`, `Xml_Parser`, `xml_parser`, and single-letter types.

## Control Flow
The file declares classes and structs with names that should match or violate the configured style. Diagnostics and fixes verify the case matcher's interpretation of acronyms, underscores, digits, and short names.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -std=c++20-or-later %s readability-identifier-naming %t -- \` `RUN:   -config='{CheckOptions: { \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-identifier-naming`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Case conversion can mishandle acronyms and existing underscores. A too-strict matcher would reject accepted project styles, while a loose matcher would miss real violations.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -std=c++20-or-later %s readability-identifier-naming %t -- \` `-config='{CheckOptions: { \` `readability-identifier-naming.ClassCase: Camel_Snake_Case, \`. This file contains 5 `RUN` command(s), 9 message checks, 9 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
