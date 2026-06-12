# Research: sources/linux/arch/parisc/kernel/vdso32/sigtramp.S

## Purpose
Provides the 32-bit vDSO rt-sigreturn trampoline and the DWARF unwind metadata debuggers need to recover a compat signal frame.

## Important APIs/Data Structures
- Assembly-visible labels: `__kernel_sigtramp_rt`.
- Notable macros/constants: `PTREGS`.

## Control Flow
Execution is encoded directly in PARISC assembly. The main visible path runs through __kernel_sigtramp_rt, using exact register, PSW, and address-space conventions rather than ordinary C call flow.

## Dependencies
- Direct header dependencies include `<asm/unistd.h>`, `<linux/linkage.h>`, `<generated/asm-offsets.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- The comments explicitly state that GDB depends on the exact instruction sequence and alignment, so small edits are ABI-breaking.
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
