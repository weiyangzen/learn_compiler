# Research: sources/linux/tools/arch/sh/include/uapi/asm/mman.h

## Purpose
This tools UAPI shim imports generic memory mapping constants for SH and defines `MAP_32BIT` as a compatibility no-op for perf.

## Important APIs/Data Structures
- Includes `<uapi/asm-generic/mman.h>`.
- Defines `MAP_32BIT` as `0`.

## Control Flow
There is no runtime flow. It only affects preprocessing.

## Dependencies
It depends on the generic mman UAPI header.

## Integration Points
Perf and shared tools code use this to avoid SH-specific guards around `MAP_32BIT`.

## Risks
The zero value is only a compatibility placeholder and does not represent SH support for x86 `MAP_32BIT` semantics.

## Test/Build Signals
Successful SH tools builds without missing `MAP_32BIT` references are expected.
