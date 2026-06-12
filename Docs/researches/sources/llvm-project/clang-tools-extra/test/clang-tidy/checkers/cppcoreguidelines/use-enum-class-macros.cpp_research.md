# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/use-enum-class-macros.cpp

## Purpose
This source file tests enum-class preference diagnostics in macro expansions. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on regular unscoped enums, macro-defined enums, and `IgnoreMacros` suffix behavior. The primary checker exercised is `cppcoreguidelines-use-enum-class`.

## Important APIs/Data Structures
Macros defined for coverage: `#define NAMED_ENUM enum E { G, H, I };`. Representative declarations/types: `UnscopedRegular`, `class`, `E`. Configuration keys visible in the file: `cppcoreguidelines-use-enum-class.IgnoreMacros`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 2 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++11-or-later`. Check suffix selection appears as: `IGNORE-MACROS`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-use-enum-class` and anchors expected behavior with 3 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-use-enum-class` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-use-enum-class` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, `CHECK-MESSAGES-IGNORE-MACROS`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-use-enum-class.IgnoreMacros`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its; language-standard differences can affect AST shape and available syntax. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 13 lines. It declares 3 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`, `CHECK-MESSAGES-IGNORE-MACROS`. Primary lit command signal: `%check_clang_tidy -std=c++11-or-later %s cppcoreguidelines-use-enum-class %t -- \ -config="{CheckOptions: {cppcoreguidelines-use-enum-class.IgnoreMacros: false}}"; %check_clang_tidy -std=c++11-or-later %s -check-suffixes=IGNORE-MACROS cppcoreguidelines-use-enum-class %t -- \ -config="{CheckOptions: {cppcoreguidelines-use-enum-class.IgnoreMacros: true}}"`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
