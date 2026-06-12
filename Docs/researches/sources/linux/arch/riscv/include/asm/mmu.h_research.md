# Research: sources/linux/arch/riscv/include/asm/mmu.h

## Purpose
Defines the per-address-space `mm_context_t` used by RISC-V MMU code and declares the early page-directory mapping helper used while building kernel mappings.

## Important APIs/Data Structures
- Callable helpers and entry points include `create_pgd_mapping`.
- Notable constants or macros include `_ASM_RISCV_MMU_H`, `MM_CONTEXT_LOCK_PMLEN`, `cntx2asid`, `cntx2version`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `create_pgd_mapping` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_BINFMT_ELF_FDPIC`, `CONFIG_RISCV_ISA_SUPM` select variants.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_BINFMT_ELF_FDPIC`, `CONFIG_RISCV_ISA_SUPM`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_BINFMT_ELF_FDPIC`, `CONFIG_RISCV_ISA_SUPM` is enabled and the corresponding RISC-V code paths are compiled or exercised.
