# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/ctype_members.cc

## Purpose
Implements DragonFly-specific `ctype<wchar_t>` behavior, including wide classification masks, case conversion, and cached narrow/widen tables.

## Important APIs/Data Structures
Defines `_M_convert_to_wmask`, `do_toupper`, `do_tolower`, widen/narrow members, and `_M_initialize_ctype`; also rebuilds locale handles when named locales are installed.

## Control Flow
The facet maps libstdc++ classification bits to DragonFly `wctype_l` categories, uses `towupper_l`/`towlower_l` for case conversion, fast-paths ASCII widen/narrow through cached tables when `_M_narrow_ok` is true, and otherwise temporarily switches thread locale with `uselocale` for narrow conversions. Initialization populates `_M_bit`, `_M_wmask`, `_M_widen`, and `_M_narrow` after checking whether single-byte ASCII round-trips cleanly.

## Dependencies
Depends on DragonFly locale APIs such as `wctype_l`, `towupper_l`, `towlower_l`, `uselocale`, and on libc helpers `btowc`/`wctob`.

## Integration Points
Supplies the DragonFly `ctype` facet used by streams, parsers, and locale-sensitive classification/conversion routines.

## Risks
The mapping from libstdc++ masks to DragonFly `wctype_l` names is central; any mismatch breaks classification. Locale switching and cache initialization also have to stay in sync with the underlying locale object.

## Test/Build Signals
Build signal: DragonFly ctype backend. Test signal: classification, case-conversion, and widen/narrow tests under multiple DragonFly locales provide the direct signals.
