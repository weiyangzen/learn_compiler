# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/d71/d71_regs.h

## Purpose
This header is the D71/D32/Linlon D6 register map and bitfield catalog. It gives chip-specific code symbolic offsets, masks, block types, limits, and packing helpers for programming display pipelines.

## Important APIs/data structures
Important groups are common block registers, GCU registers and opmodes, LPU/TBU/AXI registers, CU compositor registers, DOU timing registers, layer and writeback-layer registers, scaler/splitter/merger registers, IPS image-processing registers, and global coefficient table offsets. `enum d71_blk_type` classifies probed blocks. `struct block_header` stores `block_info`, `pipeline_info`, valid input IDs, and output IDs. `get_block_type()` extracts block type.

## Control flow
There is no executable flow beyond `get_block_type()`. D71 probe reads register headers using these offsets, maps block type to component init routines, and update paths write packed values such as `HV_SIZE()`, `HV_OFFSET()`, and `BS_SYNC_*()`.

## Dependencies
The header assumes kernel `BIT()` and integer types are available through including files.

## Integration points
Every D71 source in this subset relies on these constants: device reset/opmode/IRQ handling, component register programming, debugfs dumps, and atomic validation of hardware limits.

## Risks
Register constants are hardware ABI. Duplicate or incorrect bits can lead to misprogramming; the duplicated `LPU_IRQ_ERR` definition is harmless but notable. Limits such as max line size, scaling ratios, and merger bounds affect atomic acceptance.

## Test/build signals
Compile catches missing symbols. Hardware bring-up signals are correct block discovery, successful mode programming, interrupts that clear, and debugfs dumps with expected register names and values.
