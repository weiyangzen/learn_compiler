# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/upgrade-googletest-case.cpp

## Purpose
This large regression test validates google-upgrade-googletest-case rewrites from deprecated GoogleTest Case APIs and macros to Suite spelling across namespaces, templates, comments, and macro-like contexts.

## Important APIs/Data Structures
- Checker under test: `google-upgrade-googletest-case`.
- Top-level execution is defined by file-local `RUN` comments.
- Includes: `"gtest/gtest.h"`.
- Namespaces modeled: `nesting_ns`, `testing`, `shadow_using_ns`, `typedef_ns`, `alias_ns`.
- Types modeled: `FooTest`, `FooTypedTest`, `BarTest`, `BarTest2`, `BarTest3`, `Test`, `FooTestInfo`, `BarTestInfo`, `BarTestInfo2`, `BarTestInfo3`, `TestInfo`, `FooTestEventListener`.
- Macros modeled: `TYPED_TEST_CASE`, `TYPED_TEST_CASE_P`, `REGISTER_TYPED_TEST_CASE_P`, `INSTANTIATE_TYPED_TEST_CASE_P`, `SET_UP_TEST_CASE_MACRO_REPLACE`, `TEST_SET_UP_TEST_CASE_MACRO_WARN_ONLY`, `TEST_CASE_NAME_MACRO_REPLACE`, `TEST_CASE_NAME_MACRO_WARN_ONLY`, `ON_TEST_CASE_START_MACRO_REPLACE`, `ON_TEST_CASE_START_MACRO_WARN_ONLY`, `ON_TEST_CASE_END_MACRO_REPLACE`, `ON_TEST_CASE_END_MACRO_WARN_ONLY`.
- Callable declarations/examples include: `Dummy`, `SetUpTestCase`, `TearDownTestCase`, `SetUpTestSuite`, `TearDownTestSuite`, `Test`, `testInstantiationOnlyWarns`, `setUpTearDownCallAndReference`, `test_case_name`, `test_suite_name`, `FuncInfo`, `testInfoInstantiationOnlyWarns`.
- Expected diagnostics are encoded with 204 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 153 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-FIXES-NOSUITE: void Dummy() {}`
- `CHECK-MESSAGES: [[@LINE-1]]:1: warning: Google Test APIs named with 'case' are deprecated; use equivalent APIs named with 'suite'`
- `CHECK-FIXES: TYPED_TEST_SUITE(FooTest, FooTypes);`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The checker walks GoogleTest macro invocations and API references, rewriting deprecated Case spelling to Suite spelling where safe.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Header dependencies are intentionally synthetic or local: `"gtest/gtest.h"`.
- Important command options: `-isystem`, `-DNOSUITE`.
- Uses the synthetic GoogleTest input header from the test tree, not a host installation.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-upgrade-googletest-case`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s google-upgrade-googletest-case %t -- -- -isystem%S/Inputs` `%check_clang_tidy -check-suffix=NOSUITE %s google-upgrade-googletest-case %t -- -- -DNOSUITE -isystem%S/Inputs/gtest/nosuite`.
- FileCheck signal includes 204 diagnostic marker(s), 153 fix marker(s).
- Local size signal: 1018 source line(s).
