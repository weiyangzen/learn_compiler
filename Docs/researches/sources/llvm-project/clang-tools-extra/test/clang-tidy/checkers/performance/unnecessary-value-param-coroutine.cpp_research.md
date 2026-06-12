# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param-coroutine.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. This coroutine variant verifies the checker around coroutine parameter and promise machinery. The file has 65 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-unnecessary-value-param`
- Key classes/structs: `struct suspend_always {`, `struct suspend_never {`, `struct ReturnObject {`, `struct promise_type {`, `struct A {`
- Representative functions: `from_address`, `from_promise`, `await_ready`, `await_suspend`, `await_resume`, `get_return_object`, `return_void`, `initial_suspend`, `final_suspend`, `unhandled_exception`
Representative declarations and stubs used by the matcher include:
- `namespace std {`
- `template <class Ret, typename... T> struct coroutine_traits {`
- `using promise_type = typename Ret::promise_type;`
- `template <class Promise = void> struct coroutine_handle {`
- `static coroutine_handle from_address(void *) noexcept;`
- `static coroutine_handle from_promise(Promise &promise);`
- `constexpr void *address() const noexcept;`
- `template <> struct coroutine_handle<void> {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:40: warning: the const qualified parameter 'a'`
- `fix: ReturnObject foo_coroutine(const A a) {`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++20-or-later %s performance-unnecessary-value-param %t -- -fix-errors`; `%check_clang_tidy -std=c++20-or-later %s performance-unnecessary-value-param %t -- \`; `-config='{CheckOptions: {performance-unnecessary-value-param.IgnoreCoroutines: true}}' -fix-errors`; `%check_clang_tidy -check-suffix=ALLOWED -std=c++20-or-later %s performance-unnecessary-value-param %t -- \`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
