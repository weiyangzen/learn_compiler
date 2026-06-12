# Research: sources/linux/arch/loongarch/include/asm/kfence.h

## Purpose
Defines the LoongArch-side contract for KFENCE address classification. The file comment highlights kfence support for loongarch. author: enze li <lienze@kylinos.cn> copyright (c) 2022-2023 kylinsoft corporation..

## Important APIs/Data Structures
- structs: vm_struct
- functions/hooks: arch_kfence_init_pool, kfence_protect_page, virt_to_phys, free_vm_area, set_page_address, set_pte, preempt_disable, local_flush_tlb_one, preempt_enable

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as arch_kfence_init_pool, kfence_protect_page, virt_to_phys, free_vm_area, set_page_address, set_pte. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/kfence.h>, <linux/vmalloc.h>, <asm/pgtable.h>, <asm/tlb.h>

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
