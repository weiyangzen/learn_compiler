# Research: sources/linux/arch/riscv/include/asm/uaccess.h

## Purpose
Implements RISC-V user-memory access primitives: address untagging, SUM enable/disable, fault-tolerant loads/stores, and copy helpers.

## Important APIs/Data Structures
- Callable helpers and entry points include `__untagged_addr_remote`, `__asm_copy_to_user_sum_enabled`, `__asm_copy_from_user_sum_enabled`, `__asm_copy_to_user`, `__asm_copy_from_user`, `raw_copy_from_user`.
- Key types or ABI containers include `struct mm_struct`.
- Notable constants or macros include `_ASM_RISCV_UACCESS_H`, `untagged_addr`, `untagged_addr_remote`, `access_ok`, `__enable_user_access`, `__disable_user_access`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__untagged_addr_remote`, `__asm_copy_to_user_sum_enabled`, `__asm_copy_from_user_sum_enabled`, `__asm_copy_to_user`, `__asm_copy_from_user`, `raw_copy_from_user` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU`, `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_64BIT`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` select variants.

## Dependencies
- Explicit includes: `asm/asm-extable.h`, `asm/cpufeature.h`, `asm/pgtable.h`, `linux/errno.h`, `linux/compiler.h`, `linux/thread_info.h`, `asm/byteorder.h`, `asm/extable.h`, `asm/asm.h`, `asm-generic/access_ok.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU`, `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_64BIT`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`.

## Integration Points
Consumed by the generic MM subsystem, RISC-V page-table and TLB code, early boot mapping setup, and any code that translates between PFNs, virtual addresses, and PTE encodings.

## Risks
These definitions sit on correctness-critical MM paths. A wrong shift, mask, level-folding rule, or cache/TLB assumption can corrupt mappings, break address translation, or cause hard-to-debug memory faults.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_ISA_SUPM`, `CONFIG_MMU`, `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_64BIT`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` is enabled and the corresponding RISC-V code paths are compiled or exercised.
