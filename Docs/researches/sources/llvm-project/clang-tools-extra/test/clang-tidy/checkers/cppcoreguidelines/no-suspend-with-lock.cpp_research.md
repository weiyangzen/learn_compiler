# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/cppcoreguidelines/no-suspend-with-lock.cpp

## Purpose
This source file checks coroutine suspension while lock-like objects are live. It belongs to the `cppcoreguidelines` clang-tidy test area and focuses on coroutine promise scaffolding, lock guards, scoped locks, awaits, loops, templates, and RAII lifetime boundaries. The primary checker exercised is `cppcoreguidelines-no-suspend-with-lock`.

## Important APIs/Data Structures
Representative declarations/types: `coroutine_traits`, `coroutine_handle`, `Mutex`, `unique_lock`, `mutex`, `my_own_mutex`, `Awaiter`, `Coro`, `promise_type`, `T`, `my_container`, `unlock`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. The command matrix includes language mode(s): `c++20-or-later`. Within the source, the test arranges positive and negative examples around `cppcoreguidelines-no-suspend-with-lock` and anchors expected behavior with 22 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `cppcoreguidelines-no-suspend-with-lock` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `cppcoreguidelines-no-suspend-with-lock` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are language-standard differences can affect AST shape and available syntax; templates and delayed parsing may hide or duplicate diagnostics. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 279 lines. It declares 22 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy -std=c++20-or-later %s cppcoreguidelines-no-suspend-with-lock %t -- -- -fno-delayed-template-parsing -fexceptions`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
