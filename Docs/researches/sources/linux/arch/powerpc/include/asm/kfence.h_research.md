# Research: sources/linux/arch/powerpc/include/asm/kfence.h

## Purpose
Provides PowerPC-specific KFENCE initialization and page-protection helpers. It connects generic KFENCE logic to the architecture’s page mapping primitives.

## Important APIs/Data Structures
- `ARCH_FUNC_PREFIX` is defined for PPC64 ELFv1 symbol naming.
- Global state exports `kfence_early_init` and `kfence_disabled`.
- `disable_kfence()`, `arch_kfence_init_pool()`, and `kfence_early_init_enabled()` control enablement.
- `kfence_protect_page(unsigned long addr, bool protect)` implements guard-page protection differently on PPC64 and non-PPC64.

## Control Flow
- Early code can disable KFENCE globally before pool initialization.
- Pool init simply checks the disabled flag.
- `kfence_protect_page()` either toggles page accessibility via `__kernel_map_pages()` on PPC64 or directly updates the kernel PTE plus TLB state on other PPC builds.

## Dependencies
- Depends on generic MM and PowerPC page-table helpers.
- Non-PPC64 protection uses `virt_to_kpte()`, `pte_update()`, and `flush_tlb_kernel_range()`.

## Integration Points
- Generic KFENCE code uses these hooks to initialize the guarded pool and to flip guard pages between accessible and inaccessible states.

## Risks
- Guard-page protection must be exact; otherwise KFENCE misses bugs or corrupts unrelated mappings.
- The PPC64 and non-PPC64 implementations differ significantly, so parity bugs are possible.

## Test/Build Signals
- Compile-time coverage follows KFENCE support across PPC variants.
- Runtime validation requires KFENCE self-tests or guard-page fault testing on both PPC64 and 32-bit/other MMU paths.
