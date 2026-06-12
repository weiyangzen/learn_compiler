# Research: sources/linux/arch/powerpc/mm/copro_fault.c

## Purpose
Handles memory-fault assistance for PowerPC coprocessors such as SPU/AFU contexts. It mirrors a subset of normal page-fault logic and, on hash MMU builds, computes the SLB entry the coprocessor should use for a given effective address.

## Important APIs and Data Structures
- `copro_handle_mm_fault()` is the main fault-service entry point exported with `EXPORT_SYMBOL_GPL`.
- `copro_calculate_slb()` is conditionally built for `CONFIG_PPC_64S_HASH_MMU` and fills `struct copro_slb` for user, vmalloc, IO, or linear-map regions.
- Inputs revolve around `struct mm_struct`, `struct vm_area_struct`, `dsisr` fault bits, and page-size/segment helpers such as `get_slice_psize()` and `get_user_vsid()`.

## Control Flow
`copro_handle_mm_fault()` rejects missing `mm`/`pgd`, locates the target VMA under `mmap_lock`, validates access permissions using `DSISR_ISSTORE`, and then delegates to `handle_mm_fault()`. It converts `VM_FAULT_*` results into `0`, `-EFAULT`, or `-ENOMEM`, explicitly handling the completed-fault case where the core MM code already dropped the lock.

`copro_calculate_slb()` classifies the address region, derives page size and segment size, computes the VSID, and emits ESID/VSID fields expected by coprocessor-side SLB consumers. Invalid regions or missing VSIDs return failure.

## Dependencies
Depends on core MM fault handling, PowerPC DSISR/reg definitions, SLB/VSID helpers, and Book3S64 region/page-size helpers. The comment notes it should stay in sync with the main `do_page_fault()` path.

## Integration Points
This file bridges coprocessor faults into the normal Linux page-fault machinery and provides SLB metadata to coprocessor context-management code. It links directly against hash-MMU slice and VSID logic on ppc64.

## Risks
Because it intentionally duplicates parts of the CPU fault path, divergence from `fault.c` is the major maintenance risk. Permission checks are also architecture-specific; subtle changes in radix/hash semantics or DSISR interpretation can cause spurious `-EFAULT` or missed retry/error handling.

## Test and Build Signals
Both key routines are exported for external consumers. `copro_calculate_slb()` is build-gated by `CONFIG_PPC_64S_HASH_MMU`, while fault behavior depends on `radix_enabled()` and generic `handle_mm_fault()` semantics.
