# Research: sources/linux/arch/openrisc/include/uapi/asm/param.h

## Purpose
Publishes OpenRISC user ABI parameters such as executable page size while inheriting the generic parameter set.

## Important APIs/Data Structures
- macros/constants: `__ASM_OPENRISC_PARAM_H`, `EXEC_PAGESIZE`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm-generic/param.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.
- Also participates in the user-kernel ABI surface seen by libc, ptrace tooling, signal frames, or ELF loaders.

## Risks
This file contributes to a userspace-visible ABI, so renumbering constants or reshaping structures would break ptrace, signal, ELF, or syscall expectations outside the kernel.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users. Header export and userspace compile coverage matter because these declarations leave the kernel tree via `headers_install`.
