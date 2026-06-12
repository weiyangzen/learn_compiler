# Research: sources/gcc/libstdc++-v3/src/c++98/ios_locale.cc

## Purpose
This file provides basic `ios_base` locale initialization and imbue behavior for the classic iostream base implementation, plus explicit instantiations of legacy `basic_ios::operator void*`.

## Important APIs/Data Structures
- `ios_base::_M_init()`
- `ios_base::imbue(const locale&)`
- `_M_precision`, `_M_width`, `_M_flags`, `_M_ios_locale`
- Explicit instantiations for `basic_ios<char>::operator void*() const` and optional `wchar_t` variant

## Control Flow
`_M_init()` resets a newly initialized `ios_base` to standard defaults:
- precision `6`
- width `0`
- flags `skipws | dec`
- locale default-constructed as `locale()`

`imbue()` swaps in a new locale, calls registered callbacks with `imbue_event`, and returns the old locale.

## Dependencies
- `<ios>`
- `<locale>`

## Integration Points
- Called by `basic_ios<>::init`.
- Interacts with callback infrastructure in `ios_base`.
- The explicit `operator void*` instantiations cover C++98 members omitted from newer-source instantiation units.

## Risks
- Small file, but it defines default observable iostream state; regressions here affect stream formatting and locale propagation broadly.
- Callback side effects are external to this file.

## Test/Build Signals
- Good checks are default stream formatting state after initialization and `imbue()` callback firing/old-locale return behavior.
