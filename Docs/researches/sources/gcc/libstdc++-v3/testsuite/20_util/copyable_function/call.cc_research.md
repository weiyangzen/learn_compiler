# Research: sources/gcc/libstdc++-v3/testsuite/20_util/copyable_function/call.cc

## Purpose
Validates `std::copyable_function` construction, invocation, conversion, and move/copy semantics. It executes focused runtime checks to catch behavioral regressions in the targeted library component.

## Important APIs/Data Structures
Key APIs and macros: `VERIFY`, `static_assert`, `std::move`, `std::as_const`, `std::copyable_function<void`, `std::copyable_function`, `std::is_same_v`, `std::is_invocable_v`, `std::is_nothrow_invocable_v`, `std::invoke_result_t`, `std::move_only_function<EmptyIdFunc`.
Notable local or instantiated types: `F`, `Incomplete`, `CompleteEnum`, `EmptyIdFunc`, `Composed`, `std::copyable_function<void(Incomplete&)>`, `std::copyable_function<void(Incomplete&&)>`, `std::copyable_function<void(CompleteEnum)>`.

## Control Flow
Named test entry points include `main`. Runtime control flow is assertion-driven, with 46 `VERIFY` checks guarding expected state transitions or results. Compile-time control flow is dominated by 31 `static_assert` checks that reject invalid types, signatures, or feature values. `main` serves as the top-level harness and typically sequences one or more focused test helpers.

## Dependencies
Direct includes: `<functional>`, `<utility>`, `testsuite_hooks.h`. Testsuite directives: `{ dg-do run { target c++26 } }`; `{ dg-require-effective-target hosted }`. `testsuite_hooks.h` supplies the `VERIFY` macro used by libstdc++ runtime checks.

## Integration Points
The file integrates the new wrapper with callable objects, qualifier matching, feature macros, and construction constraints in `<functional>`. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
These assertions are sensitive to subtle trait changes, so refactors in constraints, cv/ref qualifiers, or defect-report handling can break the file without any ABI-visible change. Runtime checks are narrow by design; they catch targeted semantic regressions but may miss broader state-space issues outside the chosen sample values.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do run { target c++26 } }`; `{ dg-require-effective-target hosted }`. Passing requires all `VERIFY` assertions to succeed at runtime under the configured target mode. Compile success depends on every `static_assert` holding in the selected standard mode.
