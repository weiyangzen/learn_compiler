# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/avoid-underscore-in-googletest-name.cpp

## Purpose
This source file tests GoogleTest names containing underscores. It belongs to the `google` clang-tidy test area and focuses on TEST/TEST_F/TEST_P/TYPED_TEST macros, suite/test argument positions, typed and parameterized variants. The primary checker exercised is `google-readability-avoid-underscore-in-googletest-name`.

## Important APIs/Data Structures
Macros defined for coverage: `#define TEST(test_suite_name, test_name) void test_suite_name##test_name()`, `#define TEST_F(test_suite_name, test_name) void test_suite_name##test_name()`, `#define TEST_P(test_suite_name, test_name) void test_suite_name##test_name()`, `#define TYPED_TEST(test_suite_name, test_name) void test_suite_name##test_name()`, `#define TYPED_TEST_P(test_suite_name, test_name) void test_suite_name##test_name()`, `#define FRIEND_TEST(test_suite_name, test_name) void test_suite_name##test_name()`. These constructs are the API surface the checker observes through Clang AST and preprocessor callbacks.

## Control Flow
The lit control flow is driven by 1 `RUN:` command(s). They invoke `%check_clang_tidy` or `clang-tidy`, feed this file to the named checker, and then use FileCheck prefixes to validate diagnostics and optional rewrites. Within the source, the test arranges positive and negative examples around `google-readability-avoid-underscore-in-googletest-name` and anchors expected behavior with 35 diagnostic/note check marker(s) and 0 fix-it check marker(s).

## Dependencies
The test depends on LLVM FileCheck prefixes embedded in comments. It also relies on the `google-readability-avoid-underscore-in-googletest-name` checker implementation being registered in clang-tidy.

## Integration Points
This file integrates with LLVM's clang-tools-extra test suite through the `google-readability-avoid-underscore-in-googletest-name` check name and the `%check_clang_tidy` wrapper. The visible FileCheck prefixes are `CHECK-MESSAGES`, which connect comments in this file to expected stderr diagnostics, notes, and rewritten output. Checker options in the command line exercise configurable behavior, especially none. As a regression test, its declarations are not library code; they are fixtures for AST, preprocessor, and fix-it integration.

## Risks
Key risks are macro expansion locations can change diagnostic spelling or suppress fix-its. Changes to the checker should preserve both positive diagnostics and intentional non-diagnostics in this fixture.

## Test/Build Signals
The file has 118 lines. It declares 35 diagnostic/note FileCheck marker(s), 0 fix-it marker(s), and these check prefixes: `CHECK-MESSAGES`. Primary lit command signal: `%check_clang_tidy %s google-readability-avoid-underscore-in-googletest-name %t`. A passing test means clang-tidy emits the expected diagnostics and, where applicable, produces the exact checked rewrites for this source.
