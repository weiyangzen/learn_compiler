# Research: sources/linux/arch/x86/include/uapi/asm/unistd.h

## Purpose
Provides the x86 syscall-number dispatch header and defines the x32 syscall-number tagging bit.

## Important APIs/Data Structures
Key interfaces are `__X32_SYSCALL_BIT` and the compile-time includes of `unistd_32.h`, `unistd_x32.h`, or `unistd_64.h` depending on the ABI.

## Control Flow
Preprocessor control flow branches on `__i386__` and `__ILP32__` to include the correct generated syscall-number table, while x32 userspace uses `__X32_SYSCALL_BIT` to mark x32 syscall numbers.

## Dependencies
Depends on the generated headers listed in `uapi/asm/Kbuild`.

## Integration Points
Sits at the center of userspace syscall ABI exposure for all x86 execution models.

## Risks
Wrong dispatch or wrong x32 bit value breaks syscall numbering in libc, seccomp tooling, and low-level userspace code.

## Test/Build Signals
Build signal is successful generated-header inclusion for 32-bit, 64-bit, and x32 header exports.
