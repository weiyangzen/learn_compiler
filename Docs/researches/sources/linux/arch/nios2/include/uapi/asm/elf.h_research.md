# Research: sources/linux/arch/nios2/include/uapi/asm/elf.h

## Purpose
This header provides ELF ABI and relocation definitions for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Key types or state carriers include `elf_greg_t`, `elf_fpregset_t`.
- Important macros and constants include `_UAPI_ASM_NIOS2_ELF_H`, `R_NIOS2_NONE`, `R_NIOS2_S16`, `R_NIOS2_U16`, `R_NIOS2_PCREL16`, `R_NIOS2_CALL26`.
- The file is built around dependencies from `<linux/ptrace.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/ptrace.h>`.

## Integration Points
- This UAPI file is part of the Nios II userspace ABI surface exported by `sources/linux/arch/nios2/include/uapi/asm/Kbuild`.
- Kernel-side signal, ptrace, module, and syscall code in `sources/linux/arch/nios2/kernel/` must stay consistent with these layouts and numbers.

## Risks
- The file contributes userspace-visible ABI rules, so incompatible edits would break debuggers, loaders, or binaries built against the old contract.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_UAPI_ASM_NIOS2_ELF_H`, `R_NIOS2_NONE`, `R_NIOS2_S16`, `R_NIOS2_U16`, `R_NIOS2_PCREL16`, `R_NIOS2_CALL26` without needing fallback generic definitions.
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
