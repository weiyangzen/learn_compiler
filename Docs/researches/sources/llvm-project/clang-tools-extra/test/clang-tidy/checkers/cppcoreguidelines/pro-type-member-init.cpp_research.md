# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/pro-type-member-init.cpp

## Purpose
This source file covers the main member initialization checker behavior. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on fields, bases, arrays, references, unions, templates, macros, defaults, comments, constructors, and fix-its. The primary checker exercised is `cppcoreguidelines-pro-type-member-init`.

## Important APIs/Data Structures
Macros defined for coverage: `#define UNINITIALIZED_FIELD_IN_MACRO_BODY(FIELD) \`, `#define UNINITIALIZED_FIELD_IN_MACRO_ARGUMENT(ARGUMENT) \`, `#define UNINITIALIZED_FIELD_IN_MACRO_BODY_VIRTUAL(FIELD) \`. Representative declarations/types: `PositiveFieldBeforeConstructor`, `PositiveFieldAfterConstructor`, `PositiveSeparateDefinition`, `PositiveMixedFieldOrder`, `Template`, `NegativeFieldInitialized`, `NegativeFieldInitializedInDefinition`, `NegativeInClassInitialized`, `NegativeInClassInitializedDefaulted`, `NegativeConstructorDelegated`, `NegativeInitializedInBody`, `A`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++11,c++14,c++17`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-pro-type-member-init` and anchors expected behavior with 39 diagnostic/note check marker(s) and 54 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-pro-type-member-init` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-pro-type-member-init` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES`, `CHECK-FIXES-NOT`, `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its; fix-it checks are sensitive to formatting, initializer ordering, and include insertion; language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics; negative checks protect against false positives and are easy to break with broader matchers. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 656 lines. It declares 39 diagnostic/note FileCheck marker(s), 54 fix-it marker(s), and these check prefixes: `CHECK-FIXES`, `CHECK-FIXES-NOT`, `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -std=c++11,c++14,c++17 %s cppcoreguidelines-pro-type-member-init %t -- -- -fno-delayed-template-parsing`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
