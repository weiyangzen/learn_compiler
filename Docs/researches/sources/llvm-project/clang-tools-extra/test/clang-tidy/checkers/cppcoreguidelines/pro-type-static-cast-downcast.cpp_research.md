# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/pro-type-static-cast-downcast.cpp

## Purpose
This source file exercises static downcast diagnostics and strict-mode behavior. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on base/derived hierarchies, templates, references, pointers, private bases, and suggested `dynamic_cast` fixes. The primary checker exercised is `cppcoreguidelines-pro-type-static-cast-downcast`.

## Important APIs/Data Structures
Representative declarations/types: `Base`, `Derived`, `Base2`, `MultiDerived`, `PolymorphicBase`, `PolymorphicDerived`, `PolymorphicMultiDerived`, `B`, `D`, `pointers`, `pointers_polymorphic`, `arrays`. Configuration keys visible in the file: `cppcoreguidelines-pro-type-static-cast-downcast.StrictMode`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 2 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Check suffix selection appears as: `NSTRICT`, `NSTRICT,STRICT`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-pro-type-static-cast-downcast` and anchors expected behavior with 12 diagnostic/note check marker(s) and 6 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-pro-type-static-cast-downcast` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-pro-type-static-cast-downcast` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES-NSTRICT`, `CHECK-MESSAGES-NSTRICT`, `CHECK-MESSAGES-STRICT`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-pro-type-static-cast-downcast.StrictMode`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are fix-it checks are sensitive to formatting, initializer ordering, and include insertion; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 119 lines. It declares 12 diagnostic/note FileCheck marker(s), 6 fix-it marker(s), and these check prefixes: `CHECK-FIXES-NSTRICT`, `CHECK-MESSAGES-NSTRICT`, `CHECK-MESSAGES-STRICT`. Primary lit command signal: `%check_clang_tidy  -check-suffixes=NSTRICT,STRICT %s cppcoreguidelines-pro-type-static-cast-downcast %t; %check_clang_tidy  -check-suffix=NSTRICT %s cppcoreguidelines-pro-type-static-cast-downcast %t -- -config="{CheckOptions: {cppcoreguidelines-pro-type-static-cast-downcast.StrictMode: false}}"`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
