# Research: sources/linux/kernel/dma/Makefile

## Purpose
`kernel/dma/Makefile` maps DMA-related Kconfig symbols to object files in the generic DMA subsystem.

## Important APIs and Data Structures
This file does not define C APIs. Its important build mappings are:
- `CONFIG_HAS_DMA`: `mapping.o direct.o`
- `CONFIG_DMA_OPS_HELPERS`: `ops_helpers.o`
- `CONFIG_ARCH_HAS_DMA_OPS`: `dummy.o`
- `CONFIG_DMA_CMA`: `contiguous.o`
- `CONFIG_DMA_DECLARE_COHERENT`: `coherent.o`
- `CONFIG_DMA_API_DEBUG`: `debug.o`
- `CONFIG_SWIOTLB`: `swiotlb.o`
- `CONFIG_DMA_COHERENT_POOL`: `pool.o`
- `CONFIG_MMU`: `remap.o`
- `CONFIG_DMA_MAP_BENCHMARK`: `map_benchmark.o`

## Control Flow
The file is evaluated by Kbuild. Each `obj-$(CONFIG_...) += ...` line adds the corresponding object when the symbol is `y` or `m` according to kernel build rules.

## Dependencies
Dependencies are expressed indirectly through Kconfig. This Makefile assumes source files with matching names exist in `kernel/dma/` and that Kconfig prevents incompatible combinations.

## Integration Points
The file is the build integration layer between `kernel/dma/Kconfig` and the compiled DMA mapping implementation. It controls whether researched files such as `direct.c`, `dummy.c`, `contiguous.c`, `coherent.c`, `debug.c`, and `map_benchmark.c` enter the kernel image.

## Risks
Incorrect object selection can omit required DMA mapping functionality or include code without its dependencies. `mapping.o` and `direct.o` are tied to `HAS_DMA`, so architectures disabling DMA skip the core mapping path.

## Test/Build Signals
The main signal is the generated build command line or object list for different configs. Enabling `DMA_API_DEBUG`, `DMA_CMA`, `DMA_DECLARE_COHERENT`, or `DMA_MAP_BENCHMARK` should add the matching object.
