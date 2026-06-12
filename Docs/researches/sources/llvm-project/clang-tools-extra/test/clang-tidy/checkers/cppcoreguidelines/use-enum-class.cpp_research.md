# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/use-enum-class.cpp

## Purpose
This source file covers unscoped enum diagnostics and option-controlled ignored enum names. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on empty enums, enum class/struct suppressions, nested enums, anonymous enums, and configuration suffixes. The primary checker exercised is `cppcoreguidelines-use-enum-class`.

## Important APIs/Data Structures
Representative declarations/types: `E`, `class`, `struct`, `S`, `C`, `T`, `TC`, `U`, `ForwardE`, `foo`. Configuration keys visible in the file: `cppcoreguidelines-use-enum-class.IgnoreUnscopedEnumsInClasses`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 2 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++11-or-later`. Check suffix selection appears as: `ALL`, `ALL,DEFAULT`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-use-enum-class` and anchors expected behavior with 8 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-use-enum-class` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-use-enum-class` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES-ALL`, `CHECK-MESSAGES-DEFAULT`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-use-enum-class.IgnoreUnscopedEnumsInClasses`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 62 lines. It declares 8 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES-ALL`, `CHECK-MESSAGES-DEFAULT`. Primary lit command signal: `%check_clang_tidy -std=c++11-or-later -check-suffix=ALL,DEFAULT %s \ cppcoreguidelines-use-enum-class %t --; %check_clang_tidy -std=c++11-or-later -check-suffix=ALL %s \ cppcoreguidelines-use-enum-class %t -- \ -config="{CheckOptions: { \ cppcoreguidelines-use-enum-class.IgnoreUnscopedEnumsInClasses: true \ }}" --`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
