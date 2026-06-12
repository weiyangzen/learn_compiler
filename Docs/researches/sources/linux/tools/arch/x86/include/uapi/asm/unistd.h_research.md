# Research: sources/linux/tools/arch/x86/include/uapi/asm/unistd.h

## Purpose
`unistd.h` selects the correct x86 syscall-number header for user-space builds and defines the x32 syscall flag bit.

## Important APIs/Data Structures
- `__X32_SYSCALL_BIT` is defined as `0x40000000`.
- For non-kernel builds, `__i386__` includes `asm/unistd_32.h`, `__ILP32__` includes `asm/unistd_x32.h`, and other x86_64 builds include `asm/unistd_64.h`.

## Control Flow
There is no runtime control flow. Compile-time architecture macros choose the syscall-number namespace.

## Dependencies
- Depends on architecture macros from the compiler/toolchain.
- Includes architecture-specific syscall number headers.
- Kernel builds avoid the user-space include selection under `#ifndef __KERNEL__`.

## Integration Points
- User programs and tools use this as the architecture-neutral x86 entry point for syscall numbers.
- `__X32_SYSCALL_BIT` is used to tag x32 syscall numbers while preserving integer-expression behavior.
- The listed `unistd_32.h` and `unistd_64.h` in this subset provide selected syscall definitions for tools.

## Risks
- Wrong macro selection gives incorrect syscall numbers.
- Missing `unistd_x32.h` in a tool include path can break x32 builds.
- The x32 flag must retain its value and type expectations for existing programs.

## Test/Build Signals
- Preprocessor tests should include this under i386, x86_64, and x32 macro combinations.
- Compile checks can verify representative `__NR_*` values resolve.
- Syscall wrapper tests can validate selected numbers at runtime.
