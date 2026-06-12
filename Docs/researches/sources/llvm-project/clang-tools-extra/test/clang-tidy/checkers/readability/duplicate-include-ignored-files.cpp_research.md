# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/duplicate-include-ignored-files.cpp

## Purpose
This test validates `readability-duplicate-include` with `IgnoredFilesList`, ensuring duplicate diagnostics are suppressed for configured header-name patterns while other duplicates still report.

## Important APIs/Data Structures
It includes headers from `Inputs/duplicate-include`, regex option `pack_.*\.h`, and ordinary declarations emitted by included headers.

## Control Flow
The `RUN` lines configure ignored files and include paths, then the source repeats include directives. Check messages and fixes apply only to duplicates outside the ignored regex.

## Dependencies
The file depends on LLVM's lit substitutions and the clang-tidy test harness, primarily `%check_clang_tidy` or a direct `clang-tidy` invocation from its `RUN` lines. It also depends on Clang parsing the local C/C++ fixture declarations in this file and the headers included by the fixture. Relevant command/configuration fragments include: `RUN:   -config="{CheckOptions: {readability-duplicate-include.IgnoredFilesList: 'pack_.*\\.h'}}" \`

## Integration Points
This source is integrated as a clang-tools-extra lit regression test for `readability-duplicate-include`. It is not production library code; its API is the expected diagnostics and fix-it output consumed by FileCheck through `CHECK-MESSAGES`, `CHECK-FIXES`, `CHECK-NOTES`, and related suffixes. Changes to the corresponding clang-tidy checker should update this file when matcher behavior, diagnostic wording, or replacement text intentionally changes.

## Risks
Header names may be spelled through relative paths, include search directories, or generated locations. The ignore regex must be applied to the intended normalized name without suppressing unrelated duplicates.

## Test/Build Signals
Build/test success is a passing lit run of the declared command(s): `%check_clang_tidy %s readability-duplicate-include %t -- \` `-config="{CheckOptions: {readability-duplicate-include.IgnoredFilesList: 'pack_.*\\.h'}}" \` `-header-filter='' -- -I %S/Inputs/duplicate-include`. This file contains 3 `RUN` command(s), 1 message checks, 4 fix checks, and 0 note checks. A useful failure signal is a mismatch in warning text, diagnostic line/column, or rewritten source after `%check_clang_tidy` applies fixes.
