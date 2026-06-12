# Research: sources/gcc/libstdc++-v3/testsuite/20_util/time_point/requirements/noexcept.cc

## Purpose
Checks P0972R0’s requirement that `time_point::min()` and `time_point::max()` are `noexcept`, across standard and custom clock/duration types.

## Important APIs/data structures
- `std::chrono::time_point`.
- `noexcept(...)` expressions around `min()` and `max()`.
- Custom `Clock` type with nested `rep`, `period`, `duration`, and `time_point`.

## Control flow
- Defines aliases `tp1`, `tp2`, and `tp3` for three time-point variations.
- Uses `static_assert(noexcept(...))` for `min()` and `max()` on each alias.

## Dependencies
- Public header: `<chrono>`.
- `<ratio>` support is pulled transitively via `<chrono>`.

## Integration points
- Requirement-level test complementing `constexpr_functions.cc`.
- Ensures libstdc++ applies the noexcept guarantees generically, not just for system clock defaults.

## Risks
- It does not check other chrono APIs affected by P0972R0, only `time_point`.
- Because `Clock::now()` is only declared, not defined, this file intentionally avoids runtime use and focuses purely on type properties.

## Test/build signals
- `// { dg-do compile { target c++11 } }`.
- All signals are compile-time `static_assert`s.
