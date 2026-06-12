# Research: sources/gcc/libstdc++-v3/config/locale/generic/messages_members.cc

## Purpose
Implements the generic `messages` facet specialization as a stub that always returns the provided default string.

## Important APIs/Data Structures
Defines `messages<char>::do_get` and, when wide characters are enabled, `messages<wchar_t>::do_get`.

## Control Flow
Both functions ignore the catalog/set/message identifiers and immediately return `__dfault`.

## Dependencies
Depends only on `<locale>` and the generic `messages` class declarations.

## Integration Points
This is the behavior layer paired with the generic `messages_members.h`: generic locale builds provide the API surface but not real message catalog lookup.

## Risks
The limitation is explicit rather than accidental: applications expecting `catgets`/gettext-like lookup on the generic backend will silently get fallback strings instead.

## Test/Build Signals
Build signal: generic locale messages backend. Test signal: simple facet tests should confirm that defaults are returned unchanged and no catalog side effects occur.
