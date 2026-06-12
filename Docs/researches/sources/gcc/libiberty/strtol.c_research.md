# Research: sources/gcc/libiberty/strtol.c

## Purpose
Implements a fully local `strtol` parser so libiberty can rely on standard integer-conversion semantics even on older or partial C libraries.

## Important APIs/Data Structures
Public API: `long strtol (const char *nptr, char **endptr, int base)`. Important local data is the overflow threshold pair `cutoff`/`cutlim`, derived from `LONG_MAX` or `LONG_MIN`.

## Control Flow
The parser skips leading space, consumes an optional sign, auto-detects base 8/10/16 when `base == 0`, permits a `0x` prefix for hexadecimal parsing, and then accumulates digits using `safe-ctype` predicates. Overflow is detected before multiplication/addition by comparing against `cutoff` and `cutlim`; on overflow it clamps to `LONG_MIN` or `LONG_MAX` and sets `errno = ERANGE`. `endptr` is set to the first unconsumed character if any digits were parsed, or back to `nptr` if none were accepted.

## Dependencies
Includes `config.h`, integer limit headers, `errno.h`, and `safe-ctype.h`. Feature macros provide fallback definitions for `ULONG_MAX`, `LONG_MAX`, and `LONG_MIN`.

## Integration Points
This file is the reference implementation that the unsigned and long-long variants conceptually mirror. `test-strtol.c` exercises the family from the testsuite.

## Risks
Parsing is ASCII/byte oriented and ignores locale. There is no validation that `base` lies in the documented range, so undefined behavior is still possible for nonsensical caller input. Overflow handling is careful, but portability still depends on the fallback limit macros matching the host data model.

## Test/Build Signals
`sources/gcc/libiberty/testsuite/test-strtol.c` contains table-driven checks for normal values and overflow cases, making this one of the better-covered portability files in the set.
