# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/macro-usage.cpp

## Purpose
This source file covers the default macro-usage checker behavior. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on include guards, literal constant macros, string macros, function-like macros, variadics, and system-header/header-filter behavior. The primary checker exercised is `cppcoreguidelines-macro-usage`.

## Important APIs/Data Structures
Macros defined for coverage: `#define INCLUDE_GUARD`, `#define PROBLEMATIC_CONSTANT 0`, `#define PROBLEMATIC_CONSTANT_CHAR '0'`, `#define PROBLEMATIC_CONSTANT_WIDE_CHAR L'0'`, `#define PROBLEMATIC_CONSTANT_UTF8_CHAR u8'0'`, `#define PROBLEMATIC_CONSTANT_UTF16_CHAR u'0'`, `#define PROBLEMATIC_CONSTANT_UTF32_CHAR U'0'`, `#define PROBLEMATIC_FUNCTION(x, y) ((a) > (b) ? (a) : (b))`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++17-or-later`. Additional harness behavior: sets a header filter; includes system-header diagnostics. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-macro-usage` and anchors expected behavior with 9 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-macro-usage` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-macro-usage` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its; language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 52 lines. It declares 9 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-macro-usage -std=c++17-or-later %t -- -header-filter=.* -system-headers --`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
