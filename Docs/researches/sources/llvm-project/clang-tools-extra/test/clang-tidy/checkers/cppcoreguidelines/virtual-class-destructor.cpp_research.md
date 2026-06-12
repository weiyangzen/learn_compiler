# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/virtual-class-destructor.cpp

## Purpose
This source file tests virtual class destructor visibility and virtualness fixes. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on private/protected/public destructors, virtual functions, macros, inheritance, final classes, notes, and `--fix-notes`. The primary checker exercised is `cppcoreguidelines-virtual-class-destructor`.

## Important APIs/Data Structures
Macros defined for coverage: `#define MY_VIRTUAL virtual`, `#define CONCAT(x, y) x##y`, `#define XMACRO(COLUMN1, COLUMN2) COLUMN1 COLUMN2`. Representative declarations/types: `PrivateVirtualBaseStruct`, `PublicVirtualBaseStruct`, `ProtectedVirtualBaseStruct`, `ProtectedVirtualDefaultBaseStruct`, `PrivateNonVirtualBaseStruct`, `PublicNonVirtualBaseStruct`, `PublicNonVirtualNonBaseStruct`, `does`, `PublicImplicitNonVirtualBaseStruct`, `PublicASImplicitNonVirtualBaseStruct`, `ProtectedNonVirtualBaseStruct`, `PrivateVirtualBaseClass`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Additional harness behavior: runs with `--fix-notes`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-virtual-class-destructor` and anchors expected behavior with 55 diagnostic/note check marker(s) and 43 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-virtual-class-destructor` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-virtual-class-destructor` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-FIXES`, `CHECK-FIXES-NEXT`, `CHECK-MESSAGES`, `CHECK-MESSAGES-NOT`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its; fix-it checks are sensitive to formatting, initializer ordering, and include insertion; templates and delayed parsing may hide or duplicate diagnostics; negative checks protect against false positives and are easy to break with broader matchers. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 343 lines. It declares 55 diagnostic/note FileCheck marker(s), 43 fix-it marker(s), and these check prefixes: `CHECK-FIXES`, `CHECK-FIXES-NEXT`, `CHECK-MESSAGES`, `CHECK-MESSAGES-NOT`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-virtual-class-destructor %t -- --fix-notes`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
