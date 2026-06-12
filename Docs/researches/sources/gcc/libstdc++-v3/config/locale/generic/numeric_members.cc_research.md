# Research: sources/gcc/libstdc++-v3/config/locale/generic/numeric_members.cc

## Purpose
Implements the generic `numpunct` cache by hardcoding classic-locale separators, atoms tables, and boolean names.

## Important APIs/Data Structures
Defines `_M_initialize_numpunct` and destructors for `numpunct<char>` and `numpunct<wchar_t>`, filling `__numpunct_cache` fields for grouping, decimal point, thousands separator, atoms, and true/false names.

## Control Flow
Each initializer lazily allocates `_M_data`, fills it with classic defaults, copies the atom tables from `__num_base`, and sets `true`/`false` literals. Destructors simply delete `_M_data` because no per-locale heap strings are allocated.

## Dependencies
Depends on `<locale>` and internal numeric cache structures.

## Integration Points
Used by the generic locale backend for stream numeric formatting/parsing under classic-locale assumptions.

## Risks
The backend is straightforward but intentionally limited: no locale-specific separators or boolean names are supported beyond the classic defaults.

## Test/Build Signals
Build signal: generic numeric backend. Test signal: classic-locale numeric punctuation tests are the expected coverage.
