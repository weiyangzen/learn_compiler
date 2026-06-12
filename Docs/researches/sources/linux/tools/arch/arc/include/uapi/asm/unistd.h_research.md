# Research: sources/linux/tools/arch/arc/include/uapi/asm/unistd.h

## Purpose
This ARC UAPI mirror selects generic syscall definitions and declares ARC-specific syscall requirements and syscall numbers for tools.

## Important APIs/Data Structures
It defines `__ARCH_WANT_*` feature macros for legacy or architecture-required syscalls, maps `sys_mmap2` to `sys_mmap_pgoff`, includes `asm-generic/unistd.h`, sets `NR_syscalls`, and defines ARC-specific syscall numbers such as `__NR_cacheflush`, `__NR_arc_settls`, `__NR_arc_gettls`, `__NR_sysfs`, and `__NR_arc_usr_cmpxchg`.

## Control Flow
There is no runtime flow; compile-time syscall tables and decoders consume these constants.

## Dependencies
It depends on `asm-generic/unistd.h` and generic `__NR_arch_specific_syscall` allocation.

## Integration Points
Tools such as syscall tracers, perf utilities, or selftests can include this to understand ARC syscall numbering.

## Risks
Syscall numbers are ABI-sensitive. Feature macro changes alter which generic syscall numbers are exposed and can desynchronize tools from the kernel.

## Test/Build Signals
Compile-time validation is successful inclusion and expected ARC syscall numbers. Runtime validation is correct syscall-name/number decoding for ARC traces.
