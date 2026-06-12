# Research: sources/linux/arch/loongarch/include/asm/pgtable.h

## Purpose
Implements the LoongArch page-table abstraction layer: level sizing, region layout, entry helpers, and architecture hooks that tie the generic Linux MM code to LoongArch paging rules.

## Important APIs/Data Structures
Key types: `mm_struct`, `vm_area_struct`, `page`, `vm_fault`. Notable macros/constants: `PGDIR_SHIFT`, `PMD_SHIFT`, `PMD_SIZE`, `PMD_MASK`, `PUD_SHIFT`, `PUD_SIZE`, `PUD_MASK`, `PGDIR_SIZE`, `PGDIR_MASK`, `VA_BITS`. Key entry points: `WRITE_ONCE`, `set_p4d`, `set_pud`, `set_pmd`, `set_pmd_at`, `pgd_init`, `pud_init`, `pmd_init`, `kernel_pte_init`, `pte_val`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `WRITE_ONCE`, `set_p4d`, `set_pud`, `set_pmd`, `set_pmd_at`, `pgd_init`, `pud_init`, `pmd_init`, `kernel_pte_init`, `pte_val`. Behavior changes materially under configuration guards such as `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_KFENCE`, `CONFIG_KFENCE_NUM_OBJECTS`, `CONFIG_KASAN`, `CONFIG_TRANSPARENT_HUGEPAGE`.

## Dependencies
Direct dependencies visible in this file include `linux/compiler.h`, `asm/addrspace.h`, `asm/asm.h`, `asm/page.h`, `asm/pgtable-bits.h`, `asm-generic/pgtable-nopmd.h`, `asm-generic/pgtable-nopud.h`, `asm-generic/pgtable-nop4d.h`, `asm/highmem.h`, `linux/mm_types.h`. Important configuration gates are `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_KFENCE`, `CONFIG_KFENCE_NUM_OBJECTS`, `CONFIG_KASAN`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SMP`, `CONFIG_ARCH_HAS_PTE_SPECIAL`.

## Integration Points
It integrates tightly with generic MM and fault-handling code, which expects these arch hooks to obey Linux-wide semantics while encoding LoongArch-specific hardware details.

## Risks
MMU bitfield or invalidation mistakes here can create silent corruption, permission bypasses, or stale translations that are difficult to reproduce. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_PGTABLE_LEVELS`, `CONFIG_HIGHMEM`, `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_KFENCE`, `CONFIG_KFENCE_NUM_OBJECTS`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
