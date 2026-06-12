# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/macro-usage-custom.cpp

## Purpose
This source file checks macro-usage allow-list configuration. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on allowed `DEBUG_*`/`TEST_*` macros versus ordinary object-like and function-like macros. The primary checker exercised is `cppcoreguidelines-macro-usage`.

## Important APIs/Data Structures
Macros defined for coverage: `#define INCLUDE_GUARD`, `#define PROBLEMATIC_CONSTANT 0`, `#define PROBLEMATIC_FUNCTION(x, y) ((a) > (b) ? (a) : (b))`, `#define PROBLEMATIC_VARIADIC(...) (__VA_ARGS__)`, `#define PROBLEMATIC_VARIADIC2(x, ...) (__VA_ARGS__)`, `#define DEBUG_CONSTANT 0`, `#define DEBUG_FUNCTION(x, y) ((a) > (b) ? (a) : (b))`, `#define DEBUG_VARIADIC(...) (__VA_ARGS__)`. Configuration keys visible in the file: `cppcoreguidelines-macro-usage.AllowedRegexp`, `CheckOptions`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-macro-usage` and anchors expected behavior with 4 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-macro-usage` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-macro-usage` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially `cppcoreguidelines-macro-usage.AllowedRegexp`, `CheckOptions`. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 28 lines. It declares 4 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s cppcoreguidelines-macro-usage %t \ -config="{CheckOptions: \  {cppcoreguidelines-macro-usage.AllowedRegexp: 'DEBUG_*|TEST_*'}}" --`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
