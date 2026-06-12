# Research: sources/linux/arch/parisc/kernel/toc_asm.S

## Purpose
Implements the raw TOC entry trampoline that selects a per-CPU TOC stack, saves FP state, switches to kernel mappings, and branches into `toc_intr()`.

## Important APIs/Data Structures
- Assembly-visible labels: `toc_handler`.

## Control Flow
Execution is encoded directly in PARISC assembly. The main visible path runs through toc_handler, using exact register, PSW, and address-space conventions rather than ordinary C call flow.

## Dependencies
- Direct header dependencies include `<asm/assembly.h>`, `<linux/threads.h>`, `<linux/linkage.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
