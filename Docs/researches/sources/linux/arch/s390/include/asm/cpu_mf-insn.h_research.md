# Research: sources/linux/arch/s390/include/asm/cpu_mf-insn.h

## Purpose
Defines raw constants tied to CPU-measurement-facility instructions. The header exists so other code can build instruction wrappers and decode measurement data consistently.

## Important APIs/Data Structures
- `_ASM_S390_CPU_MF_INSN_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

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
Compile-time signal is the macro surface, especially `_ASM_S390_CPU_MF_INSN_H`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
