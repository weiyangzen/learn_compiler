# Research: sources/linux/arch/riscv/include/asm/vmalloc.h

## Purpose
Provides RISC-V memory-management definitions for `vmalloc.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `arch_vmap_pud_supported`, `arch_vmap_pmd_supported`.
- Notable constants or macros include `_ASM_RISCV_VMALLOC_H`, `IOREMAP_MAX_ORDER`, `arch_vmap_pud_supported`, `arch_vmap_pmd_supported`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `arch_vmap_pud_supported`, `arch_vmap_pmd_supported` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_HAVE_ARCH_HUGE_VMAP` select variants.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_HAVE_ARCH_HUGE_VMAP`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_HAVE_ARCH_HUGE_VMAP` is enabled and the corresponding RISC-V code paths are compiled or exercised.
