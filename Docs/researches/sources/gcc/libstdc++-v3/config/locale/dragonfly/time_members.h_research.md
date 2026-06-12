# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/time_members.h

## Purpose
Declares the DragonFly-specific inline constructors and destructor scaffolding for `__timepunct`, including locale-name ownership and cached-data lifetime management.

## Important APIs/Data Structures
Defines `__timepunct<_CharT>` constructors for default, cache-backed, and locale-backed forms, plus the destructor that frees `_M_name_timepunct`, deletes `_M_data`, and destroys `_M_c_locale_timepunct`.

## Control Flow
Constructors seed `_M_data`, `_M_c_locale_timepunct`, and `_M_name_timepunct`, duplicating the locale name when it is not the shared classic name. They then call `_M_initialize_timepunct`, and on failure free the copied name before rethrowing. The destructor mirrors that ownership model by freeing only non-shared names and then releasing cached data and locale state.

## Dependencies
Depends on the `__timepunct` template and helper methods declared elsewhere in libstdc++ locale internals, plus DragonFly locale create/destroy helpers.

## Integration Points
Supports the concrete `time_members.cc` implementation by handling object lifetime and exception safety around locale-backed time-punctuation caches.

## Risks
Ownership is the critical concern: `_M_name_timepunct` sometimes aliases a shared static string and sometimes owns a heap copy. The constructor/destructor pair must preserve that distinction to avoid leaks or invalid frees.

## Test/Build Signals
Build signal: DragonFly time facet backend. Test signal: facet construction/destruction tests and exception-safety tests during named-locale installation are the direct checks.
