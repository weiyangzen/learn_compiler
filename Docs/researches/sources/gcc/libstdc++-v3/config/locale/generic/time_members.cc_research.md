# Research: sources/gcc/libstdc++-v3/config/locale/generic/time_members.cc

## Purpose
Implements the generic `__timepunct` backend with hardcoded classic-locale date/time strings and process-global locale switching during formatting.

## Important APIs/Data Structures
Defines `_M_put` for `char` and `wchar_t` using `strftime`/`wcsftime`, plus `_M_initialize_timepunct` for both character types that populate the `__timepunct_cache` fields with classic-locale literals.

## Control Flow
`_M_put` snapshots the current process locale, switches to `_M_name_timepunct`, formats the `tm` value, and restores the previous locale. Initialization lazily allocates `_M_data` and fills it with hardcoded classic-locale formats, AM/PM strings, weekday names, abbreviated names, and month names in either narrow or wide form.

## Dependencies
Depends on `<locale>`, `<cstdlib>`, `<cstring>`, and the process-global `setlocale` model.

## Integration Points
Backs time formatting in the generic locale backend, complementing the constructor/lifetime logic in `time_members.h`.

## Risks
The use of process-global `setlocale` inherits the generic backend's concurrency limitations. Functionally, named-locale richness is absent because the cache content is hardcoded rather than extracted from OS locale data.

## Test/Build Signals
Build signal: generic time backend. Test signal: classic-locale date/time formatting tests and basic construction of named `timepunct` facets are the likely coverage points.
