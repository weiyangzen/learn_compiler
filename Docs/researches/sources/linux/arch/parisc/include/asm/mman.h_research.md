# Research: sources/linux/arch/parisc/include/asm/mman.h

## Purpose
Extends generic memory-management flags with PARISC-specific mmap/protection definitions.

## Important APIs/Data Structures
Defined inline/local routines: `arch_memory_deny_write_exec_supported`, `arch_calc_vm_flag_bits`. Important macros/constants: `arch_memory_deny_write_exec_supported`, `arch_calc_vm_flag_bits`.

## Control Flow
Compile-time constant definitions only; mm and userspace ABI code consume the values directly.

## Dependencies
Direct include dependencies: `linux/fs.h`, `uapi/asm/mman.h`.

## Integration Points
Used by syscall argument handling, memory-management code, and userspace-visible headers.

## Risks
ABI mismatch here affects `mmap`, protection flags, and compatibility with existing user programs.

## Test/Build Signals
Signals are successful build and correct behavior of memory-mapping syscalls on PARISC.
