# Research: sources/linux/arch/x86/include/uapi/asm/Kbuild

## Purpose
Controls which generated UAPI syscall-number headers are emitted for x86 userspace ABI installation.

## Important APIs/Data Structures
The significant declarations are the `generated-y` entries for `unistd_32.h`, `unistd_64.h`, and `unistd_x32.h`.

## Control Flow
Control flow is purely build-system driven: Kbuild consumes these variables during header generation and installation so userspace sees architecture-appropriate syscall number headers.

## Dependencies
Depends on the kernel build system and the generated unistd header pipeline. It is paired with `uapi/asm/unistd.h`, which dispatches to the generated outputs at compile time.

## Integration Points
Sits in the UAPI export chain for libc, toolchains, and userspace programs that need x86 syscall numbers for 32-bit, 64-bit, or x32 ABIs.

## Risks
A missing or wrong generated header entry breaks userspace ABI packaging rather than runtime kernel behavior. It can also desynchronize installed headers from actual syscall tables.

## Test/Build Signals
Primary signal is successful `headers_install` or kernel header generation for all three ABIs. Missing generated files are the direct build failure mode.
