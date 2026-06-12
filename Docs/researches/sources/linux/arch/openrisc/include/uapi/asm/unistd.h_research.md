# Research: sources/linux/arch/openrisc/include/uapi/asm/unistd.h

## Purpose
Pulls in the generated 32-bit OpenRISC syscall numbers for userspace consumers.

## Important APIs/Data Structures
- The file is mostly metadata or declarations rather than a dense implementation unit.

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm/unistd_32.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.
- Also participates in the user-kernel ABI surface seen by libc, ptrace tooling, signal frames, or ELF loaders.

## Risks
This file contributes to a userspace-visible ABI, so renumbering constants or reshaping structures would break ptrace, signal, ELF, or syscall expectations outside the kernel.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users. Header export and userspace compile coverage matter because these declarations leave the kernel tree via `headers_install`.
