# Research: sources/linux/arch/s390/include/asm/cpcmd.h

## Purpose
Declares the VM control-program command helpers used to issue CP commands from the guest. It is a narrow interface, but it crosses a virtualization boundary.

## Important APIs/Data Structures
- `__cpcmd()`: visible helper or internal step that shapes how callers use this file.
- `cpcmd()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_CPCMD_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__cpcmd`, `cpcmd`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_CPCMD_H`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
