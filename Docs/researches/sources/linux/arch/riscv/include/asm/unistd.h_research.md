# Research: sources/linux/arch/riscv/include/asm/unistd.h

## Purpose
Provides RISC-V architecture-specific definitions for `unistd.h`.

## Important APIs/Data Structures
- Notable constants or macros include `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_COMPAT_TRUNCATE64`, `__ARCH_WANT_COMPAT_FTRUNCATE64`, `__ARCH_WANT_COMPAT_FALLOCATE`, `__ARCH_WANT_COMPAT_PREAD64`, `__ARCH_WANT_COMPAT_PWRITE64`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `uapi/asm/unistd.h`.
- Compile-time behavior is gated by `CONFIG_COMPAT`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `unistd.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `unistd.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_COMPAT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
