# Research: sources/linux/arch/arm/mm/nommu.c

## Purpose
Provides the ARM noMMU memory-management glue used by uCLinux-style builds. It reserves vector memory, chooses MPU-specific setup paths, initializes boot memory, and exposes direct-mapped `ioremap` and cache helpers that fit a no-page-table environment.

## Important APIs/Data Structures
- `unsigned long vectors_base`: global exception-vector base chosen during early boot.
- `struct mpu_rgn_info mpu_rgn_info`: populated when `CONFIG_ARM_MPU` is enabled and later consumed by MPU code.
- `setup_vectors_base()`: selects high vectors or programs VBAR depending on CPU capabilities.
- `arm_mm_memblock_reserve()`, `adjust_lowmem_bounds()`, `paging_init()`: the early noMMU boot sequence.
- `__arm_ioremap_pfn()`, `__arm_ioremap_caller()`, `ioremap*()`, `pci_remap_cfgspace()`, `arch_memremap_wb()`: direct physical-to-virtual mapping helpers.

## Control Flow
- Early boot calls `arm_mm_memblock_reserve()`, which selects `vectors_base`, reserves the vector pages when applicable, and always reserves address 0.
- `adjust_lowmem_bounds()` dispatches to `pmsav7_adjust_lowmem_bounds()` or `pmsav8_adjust_lowmem_bounds()` based on `CPUID_EXT_MMFR0`, then updates `high_memory` and the memblock limit.
- `paging_init()` invokes `early_trap_init()`, runs MPU setup through `pmsav7_setup()` or `pmsav8_setup()`, and finishes with `bootmem_init()`.
- Runtime helpers mostly become thin wrappers: cache flush functions operate on direct mappings, and `ioremap` returns the physical address directly instead of building VM mappings.

## Dependencies
- Linux memblock, bootmem, folio/page, and module export infrastructure.
- ARM CP15/CPUID helpers such as `get_cr()`, `set_cr()`, `read_cpuid_ext()`, and `cpuid_feature_extract()`.
- Local MM support from `mm.h` plus external trap and MPU entry points.

## Integration Points
- Hands control to `pmsav7_*` and `pmsav8_*` files for MPU-specific region sizing and programming.
- Feeds `early_trap_init()` with the chosen vector base, so abort/vector assembly code relies on this setup.
- Exports `flush_dcache_*`, `__arm_ioremap_pfn`, `ioremap*`, and `iounmap` for wider arch and driver use.

## Risks
- The direct-return `ioremap` model assumes physical addresses are already usable as kernel addresses; misuse on a platform that violates that assumption would fail badly.
- Vector remapping depends on security extensions and build options; misconfiguration can leave vectors fixed at address 0.
- Memory bounds are truncated by MPU constraints, so unsupported RAM layouts silently lose usable memory after warnings/notices.

## Test/Build Signals
- Strongly shaped by `CONFIG_CPU_CP15`, `CONFIG_CPU_HIGH_VECTOR`, `CONFIG_ARM_MPU`, `CONFIG_CPU_V7M`, and `CONFIG_REMAP_VECTORS_TO_RAM`.
- Uses `EXPORT_SYMBOL` on the noMMU cache and mapping helpers, which indicates external in-tree consumers.
- No selftest logic exists here; practical validation is boot success, correct vector placement, and working device MMIO on noMMU ARM targets.
