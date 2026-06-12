# Research: sources/gcc/libstdc++-v3/config/locale/generic/monetary_members.cc

## Purpose
Implements the generic `moneypunct` backend by hardcoding classic-locale monetary punctuation and default formatting patterns.

## Important APIs/Data Structures
Defines `_M_initialize_moneypunct` and destructor bodies for all `char`/`wchar_t` and international/local variants, filling `__moneypunct_cache` with default decimal point, thousands separator, grouping, currency symbol, sign strings, fraction digits, and pattern atoms.

## Control Flow
Each initializer lazily allocates `_M_data`, stores fixed classic-locale values, copies `money_base::_S_atoms` into the cache, and leaves destruction to a simple `delete _M_data` because the stored strings are static literals rather than heap-allocated locale data.

## Dependencies
Depends on `<locale>` and internal monetary cache structures, but not on any OS locale APIs.

## Integration Points
Used by the generic locale backend where monetary formatting is intentionally limited to classic defaults.

## Risks
There is little algorithmic risk, but the backend is functionally narrow: no named-locale monetary data is honored. Any caller expecting locale-specific currency symbols or grouping will not get them here.

## Test/Build Signals
Build signal: generic monetary backend. Test signal: classic-locale monetary formatting tests and cache-lifetime tests are the direct validation.
