# Research: sources/linux/tools/perf/arch/powerpc/util/utils_header.h

## Purpose
- Provides small PowerPC header helpers for reading and decoding the processor version register.

## Important APIs/Data Structures
- `mfspr(rn)` emits inline assembly to read a special-purpose register.
- `SPRN_PVR` names the Processor Version Register number.
- `PVR_VER(pvr)` and `PVR_REV(pvr)` extract version and revision fields.

## Control Flow
- The macros expand inline at call sites; there is no standalone function.
- PVR field extraction is pure bit shifting and masking.

## Dependencies
- Depends on PowerPC inline assembly and `<linux/stringify.h>`.
- Used by PowerPC header CPU ID code.

## Integration Points
- Supports `get_cpuid()` and `get_cpuid_str()` in `util/header.c`.
- Keeps low-level SPR details out of higher-level perf header logic.

## Risks
- Only valid when compiled for PowerPC targets that support `mfspr`.
- Incorrect SPR or bit-field constants would produce wrong CPU IDs.

## Test/Build Signals
- Build signal is successful PowerPC compilation of inline assembly users.
- Runtime signal is correct PVR-derived CPU ID strings.
