# Research: sources/linux/arch/openrisc/include/asm/unistd.h

## Purpose
Publishes OpenRISC syscall feature-selection macros and imports the UAPI syscall-number table for the architecture.

## Important APIs/Data Structures
- macros/constants: `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_FORK`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_TIME32_SYSCALLS`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `uapi/asm/unistd.h`

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
