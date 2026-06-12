# Research: sources/linux/arch/s390/include/asm/asm-extable.h

## Purpose
Defines assembly-side exception-table record encodings and helper macros. These macros let handwritten assembly annotate faulting instructions with typed fixups understood by the s390 exception handlers.

## Important APIs/Data Structures
- `__ASM_EXTABLE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `EX_TYPE_NONE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `EX_TYPE_FIXUP`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `EX_TYPE_BPF`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `EX_TYPE_UA_FAULT`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `EX_TYPE_UA_LOAD_REG`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/stringify.h>`, `<linux/bits.h>`, `<asm/asm-const.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_EXTABLE_H`, `EX_TYPE_NONE`, `EX_TYPE_FIXUP`, `EX_TYPE_BPF`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
