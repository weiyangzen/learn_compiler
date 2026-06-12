# Research: sources/llvm-project/libc/src/__support/OSUtil/syscall.h

## Purpose
This header is the cross-platform OSUtil syscall selection point. It includes the Linux syscall facade only when building for Linux and otherwise leaves syscall support to platform-specific OSUtil code.

## Important APIs/Data Structures
Important API surface is indirect: consumers include this file to obtain `syscall_impl` and `linux_syscalls::syscall_checked` on Linux builds. The file relies on `LIBC_TARGET_OS_IS_LINUX` from properties headers.

## Control Flow
Control flow is preprocessor-only. On Linux it includes `src/__support/OSUtil/linux/syscall.h`; on other targets it contributes no runtime syscall implementation.

## Dependencies
Dependencies are visible through includes: .

## Integration Points
Integration point is shared support code that wants an OS-neutral include path for syscalls while still compiling on non-Linux targets.

## Risks
Risks: accidentally using Linux-only syscall APIs through this wrapper in non-Linux code will compile only on Linux; unsupported OS targets need separate OSUtil functionality.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
