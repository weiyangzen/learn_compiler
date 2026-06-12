# Research: sources/gcc/libstdc++-v3/testsuite/20_util/constant_wrapper/adl.cc

## Purpose
Exercises the experimental constant-wrapper facility and its language/library interactions. It primarily enforces compile-time/library-contract guarantees using preprocessing or type-system checks.

## Important APIs/Data Structures
Key APIs and macros: `static_assert`, `std::same_as<int>`, `std::cw<T`, `std::cw<1>`.
Notable local or instantiated types: `Friend`, `TemplFriend`, `HiddenFriend`, `TemplHiddenFriend`, `Member`, `ExplicitThisMember`.

## Control Flow
The file has no substantial runtime helper functions and instead relies on namespace-scope declarations or assertions. Compile-time control flow is dominated by 12 `static_assert` checks that reject invalid types, signatures, or feature values.

## Dependencies
Direct includes: `<utility>`, `<concepts>`, `testsuite_hooks.h`. Testsuite directives: `{ dg-do compile { target c++26 } }`. `testsuite_hooks.h` supplies the `VERIFY` macro used by libstdc++ runtime checks.

## Integration Points
The file integrates the constant-wrapper extension with overload resolution, ADL, operators, and versioned feature exposure. Language-version directives make the test part of the library’s standards-mode compatibility matrix.

## Risks
These assertions are sensitive to subtle trait changes, so refactors in constraints, cv/ref qualifiers, or defect-report handling can break the file without any ABI-visible change.

## Test/Build Signals
Primary build signal comes from DejaGNU directives: `{ dg-do compile { target c++26 } }`. Compile success depends on every `static_assert` holding in the selected standard mode.
