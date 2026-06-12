# Research: sources/linux/arch/openrisc/include/asm/syscalls.h

## Purpose
Declares the OpenRISC-specific syscall entry points and compat wrappers that are provided outside the generic syscall declarations.

## Important APIs/Data Structures
- declarations: `sys_or1k_atomic`, `__sys_clone`, `__sys_clone3`, `__sys_fork`
- data structures/types: `struct clone_args`
- macros/constants: `__ASM_OPENRISC_SYSCALLS_H`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm-generic/syscalls.h`

## Integration Points
- Exposes declarations such as `sys_or1k_atomic`, `__sys_clone`, `__sys_clone3`, `__sys_fork` to other OpenRISC translation units.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
