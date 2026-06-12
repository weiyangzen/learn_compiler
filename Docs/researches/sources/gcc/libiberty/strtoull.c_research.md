# Research: sources/gcc/libiberty/strtoull.c

## Purpose
Provides a `strtoull` implementation parallel to `strtoul`, gated on `HAVE_LONG_LONG`.

## Important APIs/Data Structures
Public API: `ullong_type strtoull (const char *nptr, char **endptr, int base)`. The file defines `ullong_type` and a fallback `ULLONG_MAX`.

## Control Flow
The parser performs the same whitespace/sign/prefix handling as the other integer converters, then accumulates digits with unsigned overflow detection based on `ULLONG_MAX`. Overflow returns `ULLONG_MAX` and sets `errno = ERANGE`; a leading minus sign negates the final unsigned accumulator if no overflow was detected.

## Dependencies
Includes `config.h`, limit headers, `errno.h`, `ansidecl.h`, and `safe-ctype.h`, under an outer `HAVE_LONG_LONG` guard.

## Integration Points
This is the 64-bit unsigned member of the conversion family and is exercised by the shared `test-strtol.c` harness when long long support is present.

## Risks
The same caveats as `strtoul.c` apply: no locale support, caller-owned base validity, and intentionally preserved wraparound on negative textual input. The symbol simply does not exist if `HAVE_LONG_LONG` is unset.

## Test/Build Signals
`test-strtol.c` includes `STRTOULL` normal and overflow cases when `HAVE_LONG_LONG` is enabled.
