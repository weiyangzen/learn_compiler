# Research: sources/linux/arch/arm/mm/fault-armv.c

## Purpose
- Implements ARMv4/v5-era cache-coherency adjustments needed after PTE installation, especially on CPUs without modern VIPT cache behavior.

## Important APIs/Data Structures
- `shared_pte_mask` and helpers `do_adjust_pte`, `adjust_pte`, and `make_coherent`.
- `update_mmu_cache_range` override that finalizes new PTE visibility and optional shared-cache attribute retagging.
- Boot-time diagnostics `check_writebuffer` and `check_writebuffer_bugs`.

## Control Flow
- For older architectures, `adjust_pte` walks to a sibling PTE mapping of the same physical page, optionally locks it, and uses `do_adjust_pte` to retag it with `shared_pte_mask` after flushing caches and outer cache.
- `make_coherent`/`update_mmu_cache_range` coordinate page-table installation with cache maintenance so executable/user mappings become coherent across aliases.
- The write-buffer self-check code runs at init to detect known CPU/cache hazards and enable workarounds or diagnostics.

## Dependencies
- Uses page-table walking primitives, `asm/cachetype.h`, `asm/cacheflush.h`, `asm/tlbflush.h`, and local `mm.h`.
- Depends on folio/page-cache context from the generic MM layer.

## Integration Points
- Called from the generic fault/PTE-install path when ARM-specific MMU cache updates are required.
- Interacts with outer cache maintenance and VMA interval-tree scans to find aliases of a mapped page.

## Risks
- This code exists for old cache topologies where aliasing bugs are subtle; changes can easily reintroduce self-modifying-code or shared-page corruption issues that only affect legacy CPUs.
- The page-table lock assumptions are explicitly narrow and conflict with split page-table locking on unsupported configurations.

## Test/Build Signals
- Build/runtime behavior depends strongly on `__LINUX_ARM_ARCH__` and cache topology configuration.
- Failures manifest as stale executable pages, shared mapping corruption, or boot warnings from write-buffer tests.
