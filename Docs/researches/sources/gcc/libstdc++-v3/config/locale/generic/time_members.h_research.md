# Research: sources/gcc/libstdc++-v3/config/locale/generic/time_members.h

## Purpose
Defines inline constructor/destructor logic for the generic `__timepunct` facet, managing cached data and optionally owned locale-name strings.

## Important APIs/Data Structures
Implements default, cache-backed, and locale-name constructors plus the destructor for `__timepunct<_CharT>`.

## Control Flow
Constructors initialize `_M_data`, set `_M_name_timepunct` either to the shared classic name or to a heap copy of the requested name, then call `_M_initialize_timepunct`, cleaning up the copied name if initialization throws. The destructor frees the copied name when owned, deletes `_M_data`, and destroys `_M_c_locale_timepunct`.

## Dependencies
Depends on the generic locale helpers and `__timepunct` declarations elsewhere in libstdc++.

## Integration Points
Pairs with `time_members.cc` to provide safe lifetime management for generic time-format caches.

## Risks
The same ownership distinction as the DragonFly version applies: `_M_name_timepunct` sometimes aliases a shared constant and sometimes owns memory. Getting that wrong causes leaks or invalid frees.

## Test/Build Signals
Build signal: generic time backend. Test signal: facet lifetime and exception-safety tests around named-timepunct construction are the key checks.
