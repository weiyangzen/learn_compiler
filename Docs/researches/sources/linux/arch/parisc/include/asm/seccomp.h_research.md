# Research: sources/linux/arch/parisc/include/asm/seccomp.h

## Purpose
Architecture header that defines PARISC seccomp audit architecture identifiers for native and compat syscalls.

## Important APIs/Data Structures
Important macros/constants: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`, `SECCOMP_ARCH_COMPAT`, `SECCOMP_ARCH_COMPAT_NR`, `SECCOMP_ARCH_COMPAT_NAME`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `CONFIG_COMPAT`.

## Dependencies
Direct include dependencies: `asm-generic/seccomp.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_COMPAT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT`, `CONFIG_COMPAT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
