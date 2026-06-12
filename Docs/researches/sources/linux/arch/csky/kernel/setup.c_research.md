# Research: sources/linux/arch/csky/kernel/setup.c

## Purpose
This implementation file provides the setup.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `setup_initrd`, `arch_zone_limits_init`, `csky_memblock_init`, `setup_arch`, and `EXPORT_SYMBOL` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `setup_initrd`, `arch_zone_limits_init`, `csky_memblock_init`, `setup_arch`, `EXPORT_SYMBOL`, `read_mmu_msa`, and `csky_start`. Direct dependencies exposed in the file include `linux/console.h`, `linux/memblock.h`, `linux/initrd.h`, `linux/of.h`, `linux/of_fdt.h`, `linux/start_kernel.h`, `linux/dma-map-ops.h`, `asm/sections.h`, `asm/mmu_context.h`, and `asm/pgalloc.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `setup_initrd`, `arch_zone_limits_init`, `csky_memblock_init`, `setup_arch`, and `EXPORT_SYMBOL` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/console.h`, `linux/memblock.h`, `linux/initrd.h`, `linux/of.h`, `linux/of_fdt.h`, `linux/start_kernel.h`, `linux/dma-map-ops.h`, `asm/sections.h`, `asm/mmu_context.h`, and `asm/pgalloc.h`. Conditional behavior is gated by `CONFIG_BLK_DEV_INITRD`, `CONFIG_HIGHMEM`, `CONFIG_PAGE_OFFSET_80000000`, `CONFIG_PAGE_OFFSET_A0000000`, and `CONFIG_SMP`.

## Integration Points
`sources/linux/arch/csky/kernel/setup.c` integrates upward with generic kernel subsystems through exported routines such as `setup_initrd`, `arch_zone_limits_init`, `csky_memblock_init`, `setup_arch`, `EXPORT_SYMBOL`, and `read_mmu_msa` and downward with architecture support from `linux/console.h`, `linux/memblock.h`, `linux/initrd.h`, `linux/of.h`, `linux/of_fdt.h`, and `linux/start_kernel.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_BLK_DEV_INITRD`, `CONFIG_HIGHMEM`, `CONFIG_PAGE_OFFSET_80000000`, and `CONFIG_PAGE_OFFSET_A0000000` can hide build or runtime regressions in less common configurations.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Important coverage should include configurations gated by `CONFIG_BLK_DEV_INITRD`, `CONFIG_HIGHMEM`, `CONFIG_PAGE_OFFSET_80000000`, `CONFIG_PAGE_OFFSET_A0000000`, and `CONFIG_SMP`.
