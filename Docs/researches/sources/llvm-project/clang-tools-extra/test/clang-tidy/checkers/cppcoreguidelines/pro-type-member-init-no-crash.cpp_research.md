# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/pro-type-member-init-no-crash.cpp

## Purpose
This source file guards against crashes on ill-formed recursive member declarations. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on clang-tidy error expectation, self-referential field, and remaining diagnostics. The primary checker exercised is `cppcoreguidelines-pro-type-member-init`.

## Important APIs/Data Structures
Representative declarations/types: `X`, `NoCrash`, `has`, `B`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Additional harness behavior: expects clang-tidy to report an error condition. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-pro-type-member-init` and anchors expected behavior with 3 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-pro-type-member-init` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-pro-type-member-init` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 15 lines. It declares 3 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -expect-clang-tidy-error %s cppcoreguidelines-pro-type-member-init %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
