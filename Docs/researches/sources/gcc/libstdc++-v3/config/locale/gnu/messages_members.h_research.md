# Research: sources/gcc/libstdc++-v3/config/locale/gnu/messages_members.h

## Purpose
Defines the GNU/glibc `messages` facet member functions, including locale-name ownership, locale cloning, and `bindtextdomain` integration.

## Important APIs/Data Structures
Implements `messages` constructors, `open`, destructor, and `messages_byname` construction/update logic. It stores both `_M_c_locale_messages` and `_M_name_messages`, and `open` binds a message domain to a directory before delegating to `do_open`.

## Control Flow
The locale-backed constructor copies the locale name unless it is the shared classic name, then clones the locale object last to preserve exception safety. `open` calls `bindtextdomain` and forwards to `do_open`. The destructor frees the copied name when owned and destroys the locale object. `messages_byname` can replace the stored locale and copied name when given a non-classic locale name.

## Dependencies
Depends on `<libintl.h>`, GNU locale helpers such as `_S_clone_c_locale`, and the glibc locale backend.

## Integration Points
This header provides the lifecycle and domain-binding scaffolding that the GNU `messages_members.cc` implementation builds on for real gettext/catalog lookups.

## Risks
Like the time facet headers, name ownership is subtle because `_M_name_messages` sometimes aliases a shared constant and sometimes owns a heap string. Mismanaging it would leak memory or free static storage.

## Test/Build Signals
Build signal: GNU messages backend. Test signal: named-locale facet construction, domain binding, and destruction tests are the direct coverage points.
