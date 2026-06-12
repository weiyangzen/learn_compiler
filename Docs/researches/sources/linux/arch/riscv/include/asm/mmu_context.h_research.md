# Research: sources/linux/arch/riscv/include/asm/mmu_context.h

## Purpose
Provides the architecture hooks that create, activate, switch, and deactivate RISC-V `mm_struct` contexts, including ASID and pointer-masking state.

## Important APIs/Data Structures
- Callable helpers and entry points include `switch_mm`, `activate_mm`, `init_new_context`, `DECLARE_STATIC_KEY_FALSE`, `mm_untag_mask`, `deactivate_mm`.
- Key types or ABI containers include `struct mm_struct`, `struct task_struct`.
- Notable constants or macros include `_ASM_RISCV_MMU_CONTEXT_H`, `activate_mm`, `init_new_context`, `mm_untag_mask`, `deactivate_mm`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `switch_mm`, `activate_mm`, `init_new_context`, `DECLARE_STATIC_KEY_FALSE`, `mm_untag_mask`, `deactivate_mm` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU` select variants.

## Dependencies
- Explicit includes: `linux/mm_types.h`, `asm-generic/mm_hooks.h`, `linux/mm.h`, `linux/sched.h`, `asm-generic/mmu_context.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU` is enabled and the corresponding RISC-V code paths are compiled or exercised.
