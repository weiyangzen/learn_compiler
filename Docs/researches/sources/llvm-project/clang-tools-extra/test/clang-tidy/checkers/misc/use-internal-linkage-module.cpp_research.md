# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/use-internal-linkage-module.cpp

## Purpose
exercises diagnostics and fixes for declarations that can use internal linkage, covering functions, variables, types, modules, macros, and invalid configuration.

## Important APIs/Data Structures
- declaration `GroupExportStruct1`
- declaration `GroupExportStruct2`
- declaration `NamespaceExportStruct`
- declaration `UnexportedStruct`
- declaration `StructInPrivateModuleFragment`
- declaration `single_export_fn`
- declaration `group_export_fn1`
- declaration `group_export_fn2`

## Control Flow
The lit harness executes the `RUN:` pipeline for `misc-use-internal-linkage`. `%check_clang_tidy` builds the test translation unit, runs clang-tidy, applies requested fixes into `%t`, and compares `CHECK-MESSAGES`/`CHECK-FIXES` directives. The first command is `%check_clang_tidy -std=c++20-or-later %s misc-use-internal-linkage %t`.

## Dependencies
The test is mostly self-contained and declares the needed stand-ins directly in the translation unit. The selected language standard is part of the dependency surface because several checks are version-sensitive. Module syntax and module compilation mode are relevant to this test's parsing and linkage behavior.

## Integration Points
This file sits in the clang-tools-extra lit suite as coverage for `misc-use-internal-linkage`. It integrates with the check implementation through AST matchers, preprocessor callbacks, or include analysis exercised indirectly by clang-tidy. Expected-output integration uses `CHECK-MESSAGES`, `CHECK-FIXES`.

## Risks
- Line-sensitive `CHECK-MESSAGES` annotations can become stale when declarations are moved without updating relative line references.
- Changes to `misc-use-internal-linkage` wording or fix-it placement require synchronized updates to expected diagnostics and replacements.
- Language-standard drift can turn a positive case into a parse error or make an expected diagnostic disappear.
- Module tests are sensitive to compiler flag support and to whether declarations are in the global module fragment or named module.
- Fix-it tests are brittle around whitespace, token spelling, and comments preserved by the rewriter.

## Test/Build Signals
- Source has 38 lines, 1 `RUN:` directives, 5 `CHECK` references, 0 includes, 0 macros, and 11 extracted declarations.
- Harness/mode signals: `c++20-or-later`, `%check_clang_tidy`.
- Representative expected warning: :[[@LINE-1]]:6: warning: function 'fn_in_private_module_fragment' can be made static or moved into an anonymous namespace to enforce inte...
- Fix validation is present through `CHECK-FIXES`, so generated replacements are part of the build signal.
