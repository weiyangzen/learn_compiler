# Research: sources/linux/arch/parisc/include/asm/vdso.h

## Purpose
Provides PA-RISC vDSO symbol resolution helpers and version metadata for 32-bit and 64-bit tasks.

## Important APIs/Data Structures
Important macros/constants include `__PARISC_VDSO_H__`, `VDSO64_SYMBOL`, `VDSO32_SYMBOL`, `VDSO32_SYMBOL`, `VDSO_LBASE`, `VDSO_VERSION_STRING`.

## Control Flow
Control flow is entirely compile-time: 64-bit builds include `vdso64-offsets.h`, compat or 32-bit builds include `vdso32-offsets.h`, and the macros translate a task's `vdso_base` into the requested symbol address.

## Dependencies
Direct dependencies visible in the file include `generated/vdso64-offsets.h`, `generated/vdso32-offsets.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
