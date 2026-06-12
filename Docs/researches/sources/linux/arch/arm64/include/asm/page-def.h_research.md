# Research: sources/linux/arch/arm64/include/asm/page-def.h

## Purpose
Supplies the foundational arm64 page-definition include wrapper and pulls in VDSO page-size constants used by both kernel and VDSO-facing code.

## Important APIs/Data Structures
Its effective interface is the inclusion of `<vdso/page.h>` under the arm64 page-definition guard.

## Control Flow
There is no executable flow; the header exists to centralize the lowest-level page-size definitions before richer page helpers in `page.h` and `memory.h` build on them.

## Dependencies
Depends on `linux/const.h` and `vdso/page.h`.

## Integration Points
Included early by arm64 memory/page headers so page constants remain consistent between kernel and VDSO contexts.

## Risks
Low local risk, but any inconsistency in imported page constants propagates widely into page geometry and ABI assumptions.

## Test/Build Signals
Signals are clean compilation of page and VDSO code across page-size configurations.
