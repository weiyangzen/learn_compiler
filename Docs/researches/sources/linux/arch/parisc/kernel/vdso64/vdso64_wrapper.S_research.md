# Research: sources/linux/arch/parisc/kernel/vdso64/vdso64_wrapper.S

## Purpose
This assembly file provides fixed PARISC entry points or low-level runtime support that cannot be expressed safely in C.

## Important APIs/Data Structures
- Assembly-visible labels: `vdso64_start`, `vdso64_end`.

## Control Flow
Execution is encoded directly in PARISC assembly. The main visible path runs through vdso64_start, vdso64_end, using exact register, PSW, and address-space conventions rather than ordinary C call flow.

## Dependencies
- Direct header dependencies include `<linux/linkage.h>`, `<asm/page.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
