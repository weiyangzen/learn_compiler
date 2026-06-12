# Research: sources/linux/drivers/media/pci/cobalt/m00460_evcnt_memmap_package.h

## Purpose
Defines a simple FPGA event counter register block used for stream event/frame counting.

## Important APIs/Data Structures
`struct m00460_evcnt_regmap` contains `control` and `count`. Bit masks define enable and clear.

## Control Flow
No executable flow exists. Cobalt streaming code clears and enables the counter at start and disables it at stop.

## Dependencies
Depends on exact register offsets and `uint32_t` availability.

## Integration Points
Addressed through `COBALT_CVI_EVCNT(cobalt, channel)` for inputs; output uses a related counter inside the M00514 syncgen block.

## Risks
Counter state is diagnostic/control support rather than core DMA state, but stale counters can mislead status interpretation. Clear/enable ordering matters.

## Test/Build Signals
Build validates macros used in Cobalt V4L2 code. Runtime status should show event counts increasing while streaming.
