# Research: sources/linux/arch/openrisc/include/uapi/asm/ptrace.h

## Purpose
Defines the OpenRISC userspace-visible register layout for ptrace, core dumps, and signal contexts.

## Important APIs/Data Structures
- data structures/types: `struct user_regs_struct`, `struct __or1k_fpu_state`
- macros/constants: `_UAPI__ASM_OPENRISC_PTRACE_H`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Dependencies are primarily the architecture headers and generic kernel declarations that include this contract.

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.
- Also participates in the user-kernel ABI surface seen by libc, ptrace tooling, signal frames, or ELF loaders.

## Risks
This file contributes to a userspace-visible ABI, so renumbering constants or reshaping structures would break ptrace, signal, ELF, or syscall expectations outside the kernel.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users. Header export and userspace compile coverage matter because these declarations leave the kernel tree via `headers_install`.
