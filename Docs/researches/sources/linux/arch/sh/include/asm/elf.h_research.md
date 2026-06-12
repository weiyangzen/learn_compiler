# Research: sources/linux/arch/sh/include/asm/elf.h

## Purpose
Defines the SH ELF ABI, relocation numbers, register-set types, and auxiliary-vector hooks used during exec and core-dump handling.

## Important APIs/Data Structures
- Primary callable routines include `arch_setup_additional_pages`.
- Important macros and constants include `__ASM_SH_ELF_H`, `EF_SH_PIC`, `EF_SH_FDPIC`, `R_SH_NONE`, `R_SH_DIR32`, `R_SH_REL32`, `R_SH_DIR8WPN`, `R_SH_IND12W`, ....
- Direct include dependencies visible in the file are `<linux/utsname.h>`, `<asm/auxvec.h>`, `<asm/ptrace.h>`, `<asm/user.h>`.

## Control Flow
- The file's executable flow is concentrated in `arch_setup_additional_pages`, which are the main entry points other SH code reaches.
- The file mainly shapes runtime behavior indirectly by defining the register layouts, relocation values, or ABI constants that loaders, ptrace, and dump code obey.

## Dependencies
- Direct include dependencies are `<linux/utsname.h>`, `<asm/auxvec.h>`, `<asm/ptrace.h>`, `<asm/user.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_SH_FPU`, `CONFIG_VSYSCALL`.
- Cross-file linkage is visible through extern declarations like `arch_setup_additional_pages`, `vdso_enabled`, `__kernel_vsyscall`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- User ABI consumers such as loaders, ptrace, signal delivery, core dumps, or debuggers rely on this contract staying stable.

## Risks
- ABI drift here can break loaders, core dumps, ptrace tools, or FDPIC/vDSO assumptions for existing binaries.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `arch_setup_additional_pages`.
- ABI-facing confidence comes from successful exec, signal delivery, core dumps, ptrace, or module loading on SH binaries that exercise the contract.
- File shape signal: this header is 211 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
