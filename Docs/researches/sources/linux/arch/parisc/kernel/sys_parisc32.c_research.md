# Research: sources/linux/arch/parisc/kernel/sys_parisc32.c

## Purpose
This C source file implements architecture-specific PARISC kernel support for the responsibilities centered in `sys_parisc32.c`.

## Important APIs/Data Structures
- No standalone C-callable APIs are defined; the important surface is build- or label-based.

## Control Flow
The implementation is organized around the local helpers. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/compat.h>`, `<linux/kernel.h>`, `<linux/syscalls.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
