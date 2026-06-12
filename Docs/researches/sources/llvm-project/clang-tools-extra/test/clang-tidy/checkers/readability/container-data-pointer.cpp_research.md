# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/container-data-pointer.cpp

## Purpose
This test verifies `readability-container-data-pointer`, which prefers `container.data()` over address expressions such as `&container[0]` or pointer arithmetic on vector/string storage.

## Important APIs/Data Structures
The fixtures use `std::vector`, `std::basic_string`, templates, `size_t`, macros, references, pointers, const containers, and an `IgnoredContainers` configuration that suppresses string rewrites.

## Control Flow
Two `RUN` lines check default behavior and a configured ignored-container list. Functions exercise direct calls, template instantiation, pointer/reference access, and nonzero index negative cases.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture. Relevant command/configuration fragments include: `RUN: %check_clang_tidy -check-suffixes=,CLASSIC %s readability-container-data-pointer %t -- -- -fno-delayed-template-parsing` `RUN: %check_clang_tidy -check-suffixes=,WITH-CONFIG %s readability-container-data-pointer %t -- -config="{CheckOptions: {readability-container-data-pointer.IgnoredContainers: '::std::basic_string'}}" -- -fno-delayed-template-parsing`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-container-data-pointer`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
The check must avoid rewriting empty-unsafe idioms, nonzero subscripts, ignored containers, and macro-expanded offsets. Template-dependent containers and delayed parsing make the matcher coverage important.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy -check-suffixes=,CLASSIC %s readability-container-data-pointer %t -- -- -fno-delayed-template-parsing` `%check_clang_tidy -check-suffixes=,WITH-CONFIG %s readability-container-data-pointer %t -- -config="{CheckOptions: {readability-container-data-pointer.IgnoredContainers: '::std::basic_string'}}" -- -fno-delayed-template-parsing`. This file contains 2 `RUN` command(s), 15 message checks, 12 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
