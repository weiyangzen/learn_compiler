# Research: sources/gcc/libstdc++-v3/config/os/bsd/freebsd/ctype_inline.h

## Purpose
Provides FreeBSD inline narrow and wide `ctype` classification using BSD rune helpers when needed.

## Important APIs/Data Structures
- Narrow and wide `is`/`scan_*` functions use `_M_table` when available and otherwise fall back to `__maskrune`/`__istype`.
- The narrow range path has compatibility logic for different FreeBSD header generations.

## Control Flow
- Direct tables are preferred; otherwise mask vectors are synthesized from rune APIs or per-mask fallback checks.

## Dependencies
- Depends on FreeBSD rune APIs and the dual-layout mask definitions from `ctype_base.h`.

## Integration Points
- This is the runtime classifier for the null-classic-table FreeBSD backend.

## Risks
- Supporting multiple header generations in one inline file increases maintenance risk.

## Test/Build Signals
- Compile and runtime tests should exercise both header-generation branches.
