# Research: sources/linux/arch/riscv/include/asm/page.h

## Purpose
Defines the fundamental RISC-V page, PFN, and virtual/physical translation primitives, including the kernel linear mapping layout.

## Important APIs/Data Structures
- Callable helpers and entry points include `clear_page`, `linear_mapping_va_to_pa`, `__virt_to_phys`, `__phys_addr_symbol`, `kaslr_offset`.
- Key types or ABI containers include `struct definitions`, `struct page`, `struct kernel_mapping`.
- Notable constants or macros include `_ASM_RISCV_PAGE_H`, `HPAGE_SHIFT`, `HPAGE_SIZE`, `HPAGE_MASK`, `HUGETLB_PAGE_ORDER`, `PAGE_OFFSET_L5`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `clear_page`, `linear_mapping_va_to_pa`, `__virt_to_phys`, `__phys_addr_symbol`, `kaslr_offset` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_MMU`, `CONFIG_64BIT`, `CONFIG_RISCV_ISA_ZICBOZ`, `CONFIG_DEBUG_VIRTUAL` select variants.

## Dependencies
- Explicit includes: `linux/pfn.h`, `linux/const.h`, `vdso/page.h`, `asm-generic/memory_model.h`, `asm-generic/getorder.h`.
- Compile-time behavior is gated by `CONFIG_MMU`, `CONFIG_64BIT`, `CONFIG_RISCV_ISA_ZICBOZ`, `CONFIG_DEBUG_VIRTUAL`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU`, `CONFIG_64BIT`, `CONFIG_RISCV_ISA_ZICBOZ`, `CONFIG_DEBUG_VIRTUAL` is enabled and the corresponding RISC-V code paths are compiled or exercised.
