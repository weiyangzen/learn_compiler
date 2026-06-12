# Research: sources/llvm-project/libcxx/test/std/library/description/conventions/customization.point.object/cpo.compile.pass.cpp

## Purpose
This compile-only conformance test covers library wording checks for customization point objects and niebloids. The in-file synopsis focuses on: Test for basic properties of C++20 16.3.3.3.6 [customization.point.object].; static_assert(test(std::views::reserve_hint, a));; static_assert(test(std::views::adjacent_transform<2>, [](int x, int y) { return x + y; }, a));.

## Important APIs/Data Structures
Includes `<compare>`, `<concepts>`, `<iterator>`, `<ranges>`, `<sstream>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Important local declarations include `template <class CPO, class... Args>`; `constexpr bool test(CPO& o, Args&&...) `; `static_assert(std::is_const_v<CPO>);`; `static_assert(std::is_class_v<CPO>);`; `static_assert(std::is_trivially_copyable_v<CPO>);`; `static_assert(std::is_trivially_default_constructible_v<CPO>);`.

## Control Flow
The control flow uses helper test functions or overload probes to keep individual cases isolated, uses 70 runtime `assert` checks, uses 70 `static_assert` checks. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<compare>`, `<concepts>`, `<iterator>`, `<ranges>`, `<sstream>`, `<type_traits>`, `<utility>`; local libc++ test support headers `"test_macros.h"`; lit directives `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
Integrates with library-wide customization point object rules and comparison exposition helpers that other standard library components rely on.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage; standard-version gates and deprecation warnings must stay aligned with libc++ policy.

## Test/Build Signals
Expected as a compile-only conformance test in the libc++ lit suite. A successful signal is clean compilation; runtime execution is not required. Relevant in-file directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
