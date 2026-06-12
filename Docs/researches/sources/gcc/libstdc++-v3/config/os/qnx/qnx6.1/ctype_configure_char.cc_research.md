# Research: sources/gcc/libstdc++-v3/config/os/qnx/qnx6.1/ctype_configure_char.cc

## Purpose
This translation unit supplies the QNX 6.1 `std::ctype<char>` implementation details that cannot live in headers: constructors, the classic-table accessor, and case conversion virtuals. It bridges libstdc++ locale facets to QNX's C library `toupper` and `tolower` behavior.

## Important APIs / Data Structures
- `ctype<char>::classic_table()` returns `0`, signaling that QNX uses `_Ctype` directly rather than a separate exported classic table pointer.
- Two constructors initialize facet state, `_M_del`, `_M_toupper`, `_M_tolower`, and `_M_table`.
- `do_toupper` and `do_tolower` implement scalar and range conversion through global `::toupper` and `::tolower`.
- `_Ctype` is the fallback classification table when no custom table is supplied.
- `_M_widen` and `_M_narrow` caches are zeroed, with `_M_widen_ok` and `_M_narrow_ok` reset.

## Control Flow
- `classic_table()` has trivial control flow and always returns null.
- Each constructor selects `_M_table` from the caller-supplied table or the target `_Ctype` symbol, then clears the widen/narrow caches.
- Range conversion methods iterate from `__low` to `__high`, mutating the input buffer one character at a time via the C library conversion functions.

## Dependencies
- Includes `<locale>`, `<cstdlib>`, and `<cstring>` for facet definitions, C character conversion, and `memset`.
- Depends on QNX-provided `_Ctype`, `::toupper`, and `::tolower`.
- Assumes the surrounding `std::ctype<char>` class layout matches the fields being initialized here.

## Integration Points
- Pairs with QNX `ctype_base.h` for mask definitions and `ctype_inline.h` for fast-path classification.
- Called when libstdc++ constructs the default `ctype<char>` facet for the QNX target.
- Affects all locale-aware character conversion in the standard library on this target.

## Risks
- Using global `::toupper` and `::tolower` can inherit any locale or signedness quirks from the C library implementation.
- Returning `0` from `classic_table()` is unusual and makes the constructor fallback to `_Ctype`; any caller that expects a non-null classic table must respect that convention.
- The code does not cast to `unsigned char` before passing to `::toupper`/`::tolower`, so behavior depends on the target C library tolerating negative `char` values.

## Test / Build Signals
- Build-time success requires `_Ctype` and the case-conversion functions to be declared by the QNX headers.
- Runtime confidence comes from locale and stream tests that exercise case folding and classification on `char`.
- There are no guards against table or locale mismatches, so failures would appear as incorrect parsing or casing behavior.
