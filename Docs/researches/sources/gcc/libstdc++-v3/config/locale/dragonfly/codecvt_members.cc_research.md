# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/codecvt_members.cc

## Purpose
Implements DragonFly-specific `codecvt<wchar_t, char, mbstate_t>` conversions using the thread-local locale object stored in the facet.

## Important APIs/Data Structures
Defines the standard `codecvt` virtuals such as `do_out`, `do_in`, `do_unshift`, `do_encoding`, `do_always_noconv`, `do_length`, and `do_max_length` for the wide-char specialization.

## Control Flow
Each conversion path temporarily installs `_M_c_locale_codecvt` with `uselocale`, performs conversion with `wcrtomb`, `mbrtowc`, or related multibyte primitives in a loop, records partial/error conditions according to the standard codecvt contract, and restores the old locale before returning. Length calculation uses a copied state to avoid corrupting the caller's conversion state when input ends mid-sequence.

## Dependencies
Depends on `<locale>`, `<cstring>`, `<cstdlib>`, `MB_CUR_MAX`, `MB_LEN_MAX`, and DragonFly's `uselocale` thread-locale support.

## Integration Points
Backs locale-aware wide/narrow conversions for streams and message/text processing on DragonFly, using the locale object created by the DragonFly `c_locale` backend.

## Risks
Stateful multibyte conversion is fragile: partial characters must not commit state, and the locale switch must always be restored. Wrong locale installation or mismanaged `mbstate_t` would produce invalid transcoding or hard-to-debug stream corruption.

## Test/Build Signals
Build signal: DragonFly locale codecvt backend. Test signal: wide-character stream/codecvt tests with stateful and invalid multibyte sequences on DragonFly locales are the important validators.
