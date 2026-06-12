# Research: sources/linux/arch/x86/include/asm/vmalloc.h

## Purpose
This header advertises x86 support for huge-page-backed `vmap`/`vmalloc` mappings and exposes the feature checks used to decide whether PMD- or PUD-sized mappings are allowed.

## Important APIs/data structures
- `arch_vmap_pmd_supported(pgprot_t prot)` returns whether PMD-sized virtual mappings are supported, implemented as a `boot_cpu_has(X86_FEATURE_PSE)` check.
- On x86-64, `arch_vmap_pud_supported(pgprot_t prot)` returns whether PUD-sized mappings are supported, implemented as `boot_cpu_has(X86_FEATURE_GBPAGES)`.
- Both functions are only visible when `CONFIG_HAVE_ARCH_HUGE_VMAP` is enabled.

## Control flow
The logic is simple feature gating at runtime after boot CPU feature detection: if large-page features are present, the memory-management code may use larger mapping sizes for vmalloc/vmap ranges; otherwise it falls back to smaller mappings.

## Dependencies
- Includes x86 CPU-feature detection, page definitions, and page-table area definitions.
- Depends on `CONFIG_HAVE_ARCH_HUGE_VMAP` and `CONFIG_X86_64`.

## Integration points
- Generic vmalloc/vmap code consults these hooks to decide whether large virtual mappings can be installed.
- CPU feature discovery is the authoritative source for the policy decision.

## Risks
- These helpers check CPU capability only; callers still need to ensure the requested protection and address-space constraints are compatible with huge mappings.
- The unused `prot` parameter hints that architecture policy is based only on hardware features here, which may be too coarse if future constraints appear.

## Test/build signals
- Build signal: huge-vmap-aware builds should find these architecture hooks when `CONFIG_HAVE_ARCH_HUGE_VMAP` is set.
- Runtime signal: systems with `PSE` and, on 64-bit, `GBPAGES` should be able to use larger vmalloc mappings, while others should fall back cleanly.
