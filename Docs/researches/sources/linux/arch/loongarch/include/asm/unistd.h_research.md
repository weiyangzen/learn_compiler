# Research: sources/linux/arch/loongarch/include/asm/unistd.h

## Purpose
Bridges architecture syscall numbering headers into the in-kernel LoongArch build.

## Important APIs/Data Structures
Notable macros/constants: `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_MEMFD_SECRET`, `NR_syscalls`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function.

## Dependencies
Direct dependencies visible in this file include `uapi/asm/unistd.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches.
