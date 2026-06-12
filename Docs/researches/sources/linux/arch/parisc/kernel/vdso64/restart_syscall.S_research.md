# Research: sources/linux/arch/parisc/kernel/vdso64/restart_syscall.S

## Purpose
This assembly file provides fixed PARISC entry points or low-level runtime support that cannot be expressed safely in C.

## Important APIs/Data Structures
- No standalone C-callable APIs are defined; the important surface is build- or label-based.

## Control Flow
Execution is encoded directly in PARISC assembly. The main visible path runs through its exported labels, using exact register, PSW, and address-space conventions rather than ordinary C call flow.

## Dependencies
- Direct header dependencies include `"../vdso32/restart_syscall.S"`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
