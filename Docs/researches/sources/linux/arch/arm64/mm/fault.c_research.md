# Research: sources/linux/arch/arm64/mm/fault.c

## Purpose
This file is the main ARM64 fault handler for instruction aborts, data aborts, permission faults, external aborts, MTE tag faults, pkey faults, and GCS-related access faults.

## Important APIs/Data Structures
Important interfaces include `__ptep_set_access_flags_anysz()`, `do_mem_abort()`, `do_sp_pc_abort()`, `vma_alloc_zeroed_movable_folio()`, and `tag_clear_highpages()`. Core data structures are `struct fault_info`, `struct pt_regs`, `struct vm_area_struct`, and MM fault flags/result codes.

## Control Flow
The file maps ESR fault status codes to `fault_info` handlers, then routes faults through `do_mem_abort()`. User faults largely flow into `do_page_fault()`, which derives required VMA permissions, uses an RCU VMA fast path when possible, calls `handle_mm_fault()`, and converts outcomes into signals. Kernel faults first try `fixup_exception()`, special-case spurious translations and MTE recovery, then crash through `die_kernel_fault()` if unrecoverable.

## Dependencies
It depends on generic MM fault infrastructure, exception tables from [`sources/linux/arch/arm64/mm/extable.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/extable.c), MTE helpers from [`sources/linux/arch/arm64/lib/mte.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/mte.S), and GCS mode checks from [`sources/linux/arch/arm64/mm/gcs.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/gcs.c).

## Integration Points
This file sits at the center of ARM64 MM exception handling. It integrates with page-table permission updates, KASAN/KFENCE, pKVM stage-2 fault signaling, pointer authentication-era PAN rules, pkeys, MTE tag reporting, and GCS VMA semantics.

## Risks
This is one of the highest-risk files in the subset: misclassifying a fault can kill tasks incorrectly, allow access that should fault, or panic the kernel. The combination of fast-path VMA locking, architecture ESR interpretation, and feature-specific behavior makes regressions easy to hide until specific hardware/features are enabled.

## Test/Build Signals
Signals include correct signal codes for user faults, successful recovery of annotated kernel uaccess faults, proper MTE and GCS fault behavior, and stable page-fault handling under stress, COW, pkeys, and hugetlb cases.
