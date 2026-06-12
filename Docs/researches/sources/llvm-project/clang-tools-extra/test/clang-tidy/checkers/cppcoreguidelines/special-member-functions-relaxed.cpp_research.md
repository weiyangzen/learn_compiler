# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/special-member-functions-relaxed.cpp

## Purpose
This source file covers relaxed special-member-function configuration. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on missing moves, sole default destructors, implicitly deleted copy/move operations, and warning suppression. The primary checker exercised is `cppcoreguidelines-special-member-functions`.

## Important APIs/Data Structures
Representative declarations/types: `DeclaresDestructor`, `DefinesDestructor`, `DefinesDefaultedDestructor`, `DefinesDefaultedDestructorOutside`, `DefinesCopyConstructor`, `DefinesCopyAssignment`, `DefinesMoveConstructor`, `DefinesMoveAssignment`, `DefinesNothing`, `DefinesEverything`, `DeletesEverything`, `DeletesCopyDefaultsMove`. Configuration keys visible in the file: `cppcoreguidelines-special-member-functions.AllowMissingMoveFunctions`, `cppcoreguidelines-special-member-functions.AllowSoleDefaultDtor`, `cppcoreguidelines-special-member-functions.AllowImplicitlyDeletedCopyOrMove`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-special-member-functions` and anchors expected behavior with 6 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-special-member-functions` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-special-member-functions` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-special-member-functions.AllowMissingMoveFunctions`, `cppcoreguidelines-special-member-functions.AllowSoleDefaultDtor`, `cppcoreguidelines-special-member-functions.AllowImplicitlyDeletedCopyOrMove`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 103 lines. It declares 6 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-special-member-functions %t -- -config="{CheckOptions: {cppcoreguidelines-special-member-functions.AllowMissingMoveFunctions: true, cppcoreguidelines-special-member-functions.AllowSoleDefaultDtor: true, cppcoreguidelines-special-member-functions.AllowImplicitlyDeletedCopyOrMove: true}}" --`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
