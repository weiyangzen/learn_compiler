# Research: sources/gcc/libstdc++-v3/config/os/bsd/darwin/ctype_inline.h

## Purpose
Provides Darwin inline narrow and wide `ctype` classification using BSD rune APIs when no table exists.

## Important APIs/Data Structures
- Narrow `is`/`scan_*` use either `_M_table` or BSD helpers such as `__istype` and `__maskrune`.
- Wide `do_is`/`do_scan_*` use the rune helpers directly.

## Control Flow
- Direct-table classification is used when available; otherwise the code queries BSD rune APIs to classify characters or synthesize mask vectors.

## Dependencies
- Depends on the Darwin/BSD rune interface and the mask layout from `ctype_base.h`.

## Integration Points
- This is the actual runtime classifier behind the null-classic-table Darwin backend, for both narrow and wide characters.

## Risks
- Runtime correctness is tied to non-portable rune helper semantics.

## Test/Build Signals
- Narrow and wide classification regressions should both be covered.
