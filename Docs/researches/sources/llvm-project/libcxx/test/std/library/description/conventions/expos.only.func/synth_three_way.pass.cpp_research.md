# Research: sources/llvm-project/libcxx/test/std/library/description/conventions/expos.only.func/synth_three_way.pass.cpp

## Purpose
This runtime conformance test covers exposition-only comparison helper behavior. The in-file synopsis focuses on: via std::tuple<T>(t) <=> std::tuple<U>(u), which exposes its behavior most directly; Custom three-way-comparison result types cannot satisfy standard concepts (and therefore synth-three-way); because they are not understood by std::common_comparison_category, but they can still be used in.

## Important APIs/Data Structures
Includes `"test_macros.h"`, `<cassert>`, `<compare>`, `<limits>  // quiet_NaN`, `<tuple>`, `<type_traits>`, `<utility> // declval`. Important local declarations include `template <typename T, typename U = T>`; `template <typename T, typename U>`; `constexpr auto synth_three_way(const T& t, const U& u) `; `using synth_three_way_result = decltype(std::declval<std::tuple<T>>() <=> std::declval<std::tuple<U>>());`; `struct CustomEquality `; `constexpr bool test() `.

## Control Flow
The control flow enters `main` and runs a linear sequence of conformance checks, uses helper test functions or overload probes to keep individual cases isolated, uses 32 runtime `assert` checks, uses 3 `static_assert` checks. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<cassert>`, `<compare>`, `<limits>  // quiet_NaN`, `<tuple>`, `<type_traits>`, `<utility> // declval`; local libc++ test support headers `"test_macros.h"`; lit directives `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
Integrates with library-wide customization point object rules and comparison exposition helpers that other standard library components rely on.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage.

## Test/Build Signals
Expected as a runtime conformance test in the libc++ lit suite. A successful signal is compilation plus clean execution with all `assert` checks passing. Relevant in-file directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
