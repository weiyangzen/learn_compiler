# Research: sources/linux/arch/xtensa/include/uapi/asm/unistd.h

## Purpose
- Exports Xtensa userspace syscall numbers and the special `sysxtensa` sub-operation numbers for atomic instructions.

## Important APIs/Data Structures
- Includes generated `asm/unistd_32.h`, sets `__ARCH_WANT_SYS_OLDUMOUNT`, and defines `SYS_XTENSA_*` operation numbers plus `SYS_XTENSA_COUNT`.

## Control Flow
- Userspace issues the special `sysxtensa` syscall by placing the sub-operation code in `a6` and the actual arguments in `a3`-`a5`; the comment documents that calling convention explicitly.

## Dependencies
- Depends on generated syscall-number headers.

## Integration Points
- Consumed by libc, assembly stubs, and any low-level userspace code that needs Xtensa-specific atomic syscall fallbacks.

## Risks
- The `SYS_XTENSA_*` values are ABI-stable and tied to fast-syscall support in `entry.S`; changing them would desynchronize kernel and userspace immediately.

## Test/Build Signals
- Build signal is correct header generation and inclusion by userspace syscall wrappers.
