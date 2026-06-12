# Research: sources/gcc/libstdc++-v3/config/os/bsd/dragonfly/ctype_inline.h

## Purpose
Implements DragonFly inline narrow and wide `ctype` classification using BSD rune APIs when no table exists.

## Important APIs/Data Structures
- Narrow and wide `is`/`scan_*` methods use either `_M_table` or rune helpers such as `__istype` and `__maskrune`.

## Control Flow
- Direct table lookups are used when possible; otherwise the code synthesizes masks through rune helpers.

## Dependencies
- Depends on DragonFly rune support and `ctype_base.h`.

## Integration Points
- Provides the actual runtime classifier behind the null-table DragonFly backend.

## Risks
- Mismatches between direct tables and rune-derived masks are a risk.

## Test/Build Signals
- Narrow and wide scan/classification tests are the most relevant validation.
