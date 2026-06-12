# Research: sources/gcc/libstdc++-v3/config/os/djgpp/ctype_configure_char.cc

## Purpose
Configures the DJGPP narrow `ctype<char>` facet from DJGPP classification and case-conversion tables.

## Important APIs/Data Structures
- `classic_table()` returns `__dj_ctype_flags + 1`.
- Constructors bind `_M_toupper`, `_M_tolower`, and `_M_table` from DJGPP runtime tables.
- `do_toupper` / `do_tolower` are direct table lookups.

## Control Flow
- Construction is table-driven from the start and only zeroes widen/narrow caches.

## Dependencies
- Depends on `__dj_ctype_flags`, `__dj_ctype_toupper`, and `__dj_ctype_tolower`.

## Integration Points
- Supplies the data consumed by the table-only inline classifier.

## Risks
- ABI drift in the external DJGPP tables would break classification immediately.

## Test/Build Signals
- Full-byte-range classification and case-conversion tests are useful.
