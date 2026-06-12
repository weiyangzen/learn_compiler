# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/pro-type-member-init-cxx98.cpp

## Purpose
This source file checks member initialization fix-its in C++98. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on field order, comments, arrays, bases, constructors, and syntax without modern features. The primary checker exercised is `cppcoreguidelines-pro-type-member-init`.

## Important APIs/Data Structures
Representative declarations/types: `PositiveFieldBeforeConstructor`, `PositiveFieldAfterConstructor`, `PositiveSeparateDefinition`, `PositiveMixedFieldOrder`, `PositiveAfterBaseInitializer`, `NegativeFieldInitialized`, `NegativeFieldInitializedInDefinition`, `NegativeInitializedInBody`, `NegativeAggregateType`, `TrivialType`, `PositiveUninitializedBaseOrdering`, `initializer`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++98`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-pro-type-member-init` and anchors expected behavior with 11 diagnostic/note check marker(s) and 10 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-pro-type-member-init` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-pro-type-member-init` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES`, `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are fix-it checks are sensitive to formatting, initializer ordering, and include insertion; language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 116 lines. It declares 11 diagnostic/note FileCheck marker(s), 10 fix-it marker(s), and these check prefixes: `CHECK-FIXES`, `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -std=c++98 %s cppcoreguidelines-pro-type-member-init %t -- -- -fno-delayed-template-parsing`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
