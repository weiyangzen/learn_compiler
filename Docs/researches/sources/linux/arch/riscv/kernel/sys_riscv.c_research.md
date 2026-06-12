# Research: sources/linux/arch/riscv/kernel/sys_riscv.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/sys_riscv.c`. If PROT_WRITE is specified then extend that to PROT_READ protection_map[VM_WRITE] is now going to select shadow stack encodings. So specifying PROT_WRITE actually should select protection_map [VM_WRITE | VM_READ]

## Important APIs/Data Structures
Top-level routines include `riscv_sys_mmap`, `SYSCALL_DEFINE6`, `defined`, `userspace`, `__riscv_sys_ni_syscall`.

## Control Flow
Top-level flow is organized around `riscv_sys_mmap`, `SYSCALL_DEFINE6`, `defined`, with the remaining helpers covering subordinate paths and validation steps. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/syscalls.h>`, `<asm/cacheflush.h>`, `<asm-generic/mman-common.h>`.

## Integration Points
Registration or externally visible hooks include `SYSCALL_DEFINE6(mmap, unsigned long, addr, unsigned long, len,`; `SYSCALL_DEFINE6(mmap2, unsigned long, addr, unsigned long, len,`; `SYSCALL_DEFINE3(riscv_flush_icache, uintptr_t, start, uintptr_t, end,`; `/* Not defined using SYSCALL_DEFINE0 to avoid error injection */`. Within the allowed subset, `defined` is referenced by `process.c`, `setup.c`, `sys_hwprobe.c`; `userspace` is referenced by `kprobes.c`, `process.c`, `signal.c`; `__riscv_sys_ni_syscall` is referenced by `syscall_table.c`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `SYSCALL_DEFINE6(mmap, unsigned long, addr, unsigned long, len,`; `SYSCALL_DEFINE6(mmap2, unsigned long, addr, unsigned long, len,`; `SYSCALL_DEFINE3(riscv_flush_icache, uintptr_t, start, uintptr_t, end,`; `/* Not defined using SYSCALL_DEFINE0 to avoid error injection */`.
