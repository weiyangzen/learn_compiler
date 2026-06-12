# Research: sources/gcc/libstdc++-v3/config/os/vxworks/ctype_configure_char.cc

## Purpose
This file implements the VxWorks-specific `std::ctype<char>` construction and case conversion logic while handling differences between pre-7 kernel mode and newer/RTP environments. It chooses the appropriate classification table source and the correct upper/lower conversion entry points for the active VxWorks family.

## Important APIs / Data Structures
- In legacy pre-7 kernel mode, `classic_table()` returns `__ctype`.
- Otherwise, `classic_table()` returns `_Getpctype()`, and macros alias `__toupper` to `_CToupper` and `__tolower` to `_CTolower`.
- Constructors initialize `_M_table` from either the caller's table or `classic_table()`, zero `_M_widen` / `_M_narrow`, and reset the cache-validity flags.
- Scalar and range `do_toupper` / `do_tolower` call the version-selected upper/lower conversion functions.

## Control Flow
- Compile-time branching selects the table source and conversion API based on VxWorks version and mode.
- Runtime constructor flow is otherwise simple: set facet fields, clear caches, and store the classification table pointer.
- Range conversion methods mutate buffers in place one character at a time.

## Dependencies
- Includes `<_vxworks-versions.h>`, `<locale>`, `<cstdlib>`, and `<cstring>`.
- Depends on VxWorks libc symbols such as `__ctype`, `_Getpctype`, `_CToupper`, and `_CTolower`.
- Relies on libstdc++ facet internals including `_M_table`, `_M_toupper`, `_M_tolower`, and cache arrays.

## Integration Points
- Pairs with `vxworks/ctype_base.h` for mask semantics and `vxworks/ctype_inline.h` for classification.
- Provides the default `std::ctype<char>` facet implementation for VxWorks libstdc++ builds.
- Affects all standard library components that perform locale-aware character conversion.

## Risks
- The branch-dependent API surface is fragile; missing or renamed VxWorks symbols break one environment but not necessarily the other.
- `_M_toupper` and `_M_tolower` are initialized to null here and not used by `do_toupper` / `do_tolower`, which is correct for this implementation but easy to misunderstand if future code expects table-backed conversion.
- Character signedness behavior is delegated to the selected VxWorks conversion routine.

## Test / Build Signals
- Build-time signal must cover both legacy and modern VxWorks configurations because the source contains compile-time feature splits.
- Runtime signal comes from locale and stream tests that exercise classification and case conversion on each supported branch.
- There are no self-tests validating that `classic_table()` and the conversion entry points are mutually consistent.
