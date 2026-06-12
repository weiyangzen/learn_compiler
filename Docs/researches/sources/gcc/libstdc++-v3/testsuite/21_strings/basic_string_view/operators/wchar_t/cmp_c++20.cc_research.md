# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string_view/operators/wchar_t/cmp_c++20.cc

## Purpose
This run-focused wide-character test validates non-member comparison operators for `basic_string_view` in c++20. It is part of the libstdc++ conformance net for non-owning string views and keeps edge-case behavior stable across overload sets and language modes.

## Important APIs/Data Structures
Important APIs are operator==, operator!=, relational operators, operator<=>. Key data structures are std::basic_string_view, std::wstring_view. Local test entry points and scaffolding are test01, test02, main.

## Control Flow
test01, test02, main build one or more string views, call the targeted operation, and validate the observed result through 225 `VERIFY` checks and 1 `static_assert` checks where applicable. Several files mirror the runtime path in a constexpr helper so constant-evaluation support is checked explicitly.

## Dependencies
Direct dependencies are <string_view>, <testsuite_hooks.h>. Most files rely on `<string_view>` plus `testsuite_hooks.h`, with `<string>`, `<algorithm>`, or `testsuite_allocator.h` added only for conversion and allocator coverage.

## Integration Points
The report target integrates with the libstdc++ DejaGnu testsuite through `dg-*` directives and checks public contracts shared by `std::string_view`, `std::wstring_view`, and explicit `basic_string_view<CharT, Traits>` instantiations.

## Risks
The main regression risk is silent drift in overload resolution, constexpr availability, pointer/iterator invariants, or boundary handling for empty inputs and out-of-range positions.

## Test/Build Signals
The primary signal is a clean `run` result under c++20: `main` must complete with all `VERIFY` checks satisfied and no unexpected exception or debug failure outside the behavior being targeted.
