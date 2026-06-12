# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/special-member-functions-cxx-03.cpp

## Purpose
This source file checks special-member-function diagnostics in C++98. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on destructors and copy operations without C++11 move semantics. The primary checker exercised is `cppcoreguidelines-special-member-functions`.

## Important APIs/Data Structures
Representative declarations/types: `DefinesDestructor`, `DefinesCopyConstructor`, `DefinesCopyAssignment`, `DefinesNothing`, `DefinesEverything`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++98`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-special-member-functions` and anchors expected behavior with 3 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-special-member-functions` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-special-member-functions` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are language-standard differences can affect AST shape and available syntax. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 26 lines. It declares 3 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -std=c++98 %s cppcoreguidelines-special-member-functions %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
