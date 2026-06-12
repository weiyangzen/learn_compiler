# Research: sources/linux/arch/s390/include/asm/dwarf.h

## Purpose
Provides assembly-friendly DWARF call-frame-information macros. It is part of the unwind/debug metadata toolchain rather than runtime logic.

## Important APIs/Data Structures
- `_ASM_S390_DWARF_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CFI_STARTPROC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CFI_ENDPROC`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CFI_DEF_CFA_OFFSET`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CFI_ADJUST_CFA_OFFSET`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `CFI_RESTORE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_DWARF_H`, `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_DEF_CFA_OFFSET`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
