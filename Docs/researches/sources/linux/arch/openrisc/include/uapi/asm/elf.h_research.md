# Research: sources/linux/arch/openrisc/include/uapi/asm/elf.h

## Purpose
Defines the OpenRISC ELF ABI surface: relocation numbers, machine identifiers, register dump layout, and auxiliary constants used by loaders, debuggers, and core-dump code.

## Important APIs/Data Structures
- data structures/types: `struct user_regs_struct`, `struct __or1k_fpu_state`
- macros/constants: `_UAPI__ASM_OPENRISC_ELF_H`, `R_OR1K_NONE`, `R_OR1K_32`, `R_OR1K_16`, `R_OR1K_8`, `R_OR1K_LO_16_IN_INSN`, `R_OR1K_HI_16_IN_INSN`, `R_OR1K_INSN_REL_26`, `R_OR1K_GNU_VTENTRY`, `R_OR1K_GNU_VTINHERIT`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm/ptrace.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.
- Also participates in the user-kernel ABI surface seen by libc, ptrace tooling, signal frames, or ELF loaders.

## Risks
This file contributes to a userspace-visible ABI, so renumbering constants or reshaping structures would break ptrace, signal, ELF, or syscall expectations outside the kernel.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users. Header export and userspace compile coverage matter because these declarations leave the kernel tree via `headers_install`.
