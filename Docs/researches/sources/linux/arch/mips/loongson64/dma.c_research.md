# Research: sources/linux/arch/mips/loongson64/dma.c

## Purpose
- Implements Loongson64 DMA address translation with embedded node-ID bits and initializes SWIOTLB.

## Important APIs/Data Structures
- `phys_to_dma()` and `dma_to_phys()` XOR and reinsert two node-ID bits between the 48-bit physical layout and the platform DMA layout using `node_id_offset`.
- `plat_swiotlb_setup()` unconditionally calls `swiotlb_init(true, SWIOTLB_VERBOSE)`.

## Control Flow
- The mapping functions are pure transforms keyed by the node-ID field, while setup always enables SWIOTLB during early platform init.

## Dependencies
- Depends on `node_id_offset` established by early bridge configuration in `init.c` and on firmware-derived address-space conventions.

## Integration Points
- Matches the NUMA-aware memory layout and is consumed by the generic DMA API for Loongson64 device drivers.

## Risks
- If `node_id_offset` is wrong, DMA addresses point at the wrong node or wrong physical memory; this is a system-wide correctness issue.

## Test/Build Signals
- Healthy signals are correct DMA on multi-node systems and SWIOTLB initialization messages during boot.
