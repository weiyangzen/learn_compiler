# Research: sources/gcc/libiberty/strtoul.c

## Purpose
Implements `strtoul` locally so unsigned integer parsing is available even on incomplete host C libraries.

## Important APIs/Data Structures
Public API: `unsigned long strtoul (const char *nptr, char **endptr, int base)`. Important local state includes `acc`, `cutoff`, `cutlim`, and a `neg` flag that preserves standard wraparound behavior for leading minus signs.

## Control Flow
The function follows the same scanning stages as `strtol`: skip space, parse sign, resolve the base, parse digits, and guard multiplication/addition with precomputed unsigned overflow thresholds. On overflow it returns `ULONG_MAX` and sets `errno = ERANGE`. If a minus sign was present without overflow, it returns `-acc` as an unsigned value, matching standard `strtoul` behavior.

## Dependencies
Includes `config.h`, integer limit headers, `errno.h`, `ansidecl.h`, and `safe-ctype.h`, with a local fallback for `ULONG_MAX`.

## Integration Points
This unsigned variant is part of the same conversion family exercised by `test-strtol.c`.

## Risks
Base validity is still caller-controlled. The standard but surprising negative-input wraparound behavior is preserved, which is correct but easy for higher-level code to misuse.

## Test/Build Signals
`test-strtol.c` contains direct `STRTOUL` checks, including overflow expectations when `SIZEOF_LONG == 4`.
