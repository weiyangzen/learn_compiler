# Research: sources/linux/drivers/media/pci/cobalt/m00479_clk_loss_detector_memmap_package.h

## Purpose
Defines the FPGA clock-loss detector register block used to detect missing or invalid input pixel clocks.

## Important APIs/Data Structures
`struct m00479_clk_loss_detector_regmap` contains control, status, reference-clock count value, and test-clock count value. Bit masks cover enable and clock-missing status.

## Control Flow
No executable flow exists. Streaming setup programs reference/test counts and enables detection; IRQ handling reads status and restarts detection if the clock is missing.

## Dependencies
Depends on register layout and timing calculations from V4L2 DV timings and the freewheel clock frequency register.

## Integration Points
Addressed through `COBALT_CVI_CLK_LOSS(cobalt, channel)`. Used by input streaming, IRQ lock recovery, and diagnostic status.

## Risks
Threshold calculations are sensitive to clock units; overly strict values can produce false clock-loss events, while loose values can delay detection.

## Test/Build Signals
Runtime signals include `clock-missing` versus `found-clock` in log status and expected recovery behavior during input clock removal/restoration.
