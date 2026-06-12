# Research: sources/linux/arch/riscv/kernel/Makefile.syscalls

## Purpose
Lists which syscall ABI generators apply to 32-bit and 64-bit RISC-V so the generic syscall-table machinery emits the right tables.

## Important APIs/Data Structures
- Kbuild-facing lines are the real API surface here: `syscall_abis_32 += riscv memfd_secret`, `syscall_abis_64 += riscv rlimit memfd_secret`.

## Control Flow
There is no runtime control flow. Kbuild reads the `syscall_abis_32` and `syscall_abis_64` lists and feeds them into the syscall-table generation scripts.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Downstream build dependencies are expressed through `syscall_abis_32 += riscv memfd_secret`, `syscall_abis_64 += riscv rlimit memfd_secret`.

## Integration Points
Directly consumed by the kernel syscall generation infrastructure and indirectly by `syscall_table.o` and `compat_syscall_table.o`.

## Risks
If these ABI lists drift from the actual syscall entry code, generated tables will miss calls or expose the wrong compat surface.

## Test/Build Signals
The main signals are successful syscall-table generation and matching build outputs for the native and compat tables.
