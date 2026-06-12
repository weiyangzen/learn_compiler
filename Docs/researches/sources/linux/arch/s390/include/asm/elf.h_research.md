# Research: sources/linux/arch/s390/include/asm/elf.h

## Purpose
Describes the s390 ELF ABI: relocation numbers, loader characteristics, and architecture-specific process setup hooks. It binds the architecture to the executable format consumed by the kernel and toolchain.

## Important APIs/Data Structures
- `struct linux_binprm`: named data layout or tagged type defined here and consumed by other s390 code.
- `arch_setup_additional_pages()`: visible helper or internal step that shapes how callers use this file.
- `__ASMS390_ELF_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `R_390_NONE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `R_390_8`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `R_390_12`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `R_390_16`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `R_390_32`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/ptrace.h>`, `<asm/syscall.h>`, `<asm/user.h>`, `<linux/sched/mm.h>	/* for task_struct */`, `<asm/mmu_context.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `arch_setup_additional_pages`, `struct linux_binprm`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- The file describes binary layouts or trap conventions that must stay aligned with hardware, firmware, or toolchain expectations.
- Consumers often assume field sizes and bit positions exactly, so structure packing or macro drift is high risk.
- Because the interface is architecture-specific, regressions are usually caught only on s390 hardware or emulation.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASMS390_ELF_H`, `R_390_NONE`, `R_390_8`, `R_390_12`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
