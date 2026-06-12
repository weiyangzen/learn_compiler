# Research: sources/linux/arch/arm64/include/asm/mmu.h

## Purpose
Defines the arm64 `mm_context_t` layout and MMU-related architecture declarations, including ASID tagging, KPTI/KASLR interactions, and early mapping setup hooks.

## Important APIs/Data Structures
Key interfaces are `MMCF_AARCH32`, `USER_ASID_FLAG`, `mm_context_t`, the `ASID(mm)` accessor, `arm64_kernel_unmapped_at_el0()`, memory-init declarations such as `arm64_memblock_init()`, mapping helpers like `create_mapping_noalloc()` and `create_pgd_mapping()`, `kaslr_requires_kpti()`, `kpti_install_ng_mappings()`, and the `page_alloc_available` flag.

## Control Flow
The most important logic is in `ASID(mm)` and `kaslr_requires_kpti()`. The file documents why ASIDs must be read atomically across rollover races, and why KASLR may still require KPTI unless E0PD can provide equivalent protection. The rest of the header exposes MMU setup hooks used during early boot and memory-map construction.

## Dependencies
Depends on CPU feature probing, compat support, page-table types, and the early mapping code implemented elsewhere in the architecture MM subsystem.

## Integration Points
Consumed by scheduling and TLB code for ASID handling, by early arm64 memory initialization, and by KPTI/KASLR setup paths that decide whether to install non-global mappings.

## Risks
ASID races and KPTI decisions are security- and correctness-sensitive. Misreading context IDs or deciding incorrectly about KPTI can cause stale-TLB bugs or weaken isolation between EL0 and the kernel.

## Test/Build Signals
Signals include correct ASID rollover behavior under memory pressure, successful KPTI/KASLR boots, and stable early mapping creation during boot and hibernate/kexec paths.
