# Research: sources/linux/arch/x86/include/uapi/asm/prctl.h

## Purpose
Defines x86 architecture-specific `arch_prctl` request numbers and related flag values for FS/GS base control, CPUID faulting, xstate permissions, tagged addressing hooks, and shadow stack management.

## Important APIs/Data Structures
Important constants are `ARCH_SET_GS`, `ARCH_SET_FS`, `ARCH_GET_CPUID`, `ARCH_REQ_XCOMP_PERM`, `ARCH_MAP_VDSO_*`, tagged-addressing requests, shadow-stack operations like `ARCH_SHSTK_ENABLE`, and state bits `ARCH_SHSTK_SHSTK` / `ARCH_SHSTK_WRSS`.

## Control Flow
Userspace passes these opcodes into `arch_prctl`, and kernel arch-specific syscall handling switches on the numeric request to perform the corresponding task.

## Dependencies
Standalone UAPI syscall-command header.

## Integration Points
Serves as the command namespace connecting userspace runtimes, loaders, debuggers, and CET/xstate-aware applications to x86 arch-specific process control.

## Risks
Opcode stability is critical for userspace ABI. Features like CPUID faulting, xstate permissions, and shadow stack state are security- and correctness-sensitive.

## Test/Build Signals
Build signal is header export and libc integration. Runtime signal is successful `arch_prctl` operations for FS/GS, CET, and xstate management.
