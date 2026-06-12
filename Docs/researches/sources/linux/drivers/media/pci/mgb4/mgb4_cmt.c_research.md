# Research: sources/linux/drivers/media/pci/mgb4/mgb4_cmt.c

## Purpose
`mgb4_cmt.c` programs FPGA clock-management tile values for MGB4 video input and output timing ranges.

## Important APIs/Data Structures
Exports are `mgb4_cmt_set_vout_freq` and `mgb4_cmt_set_vin_freq_range`. Static lookup tables hold CMT register values, register addresses, and supported frequencies; `freq_srch` selects the closest table index.

## Control Flow
For output, a requested pixel clock is mapped to a CMT table row, values are written to the CMT register window, and the selected frequency is returned. For input, a frequency range selects min/max programming for the input channel. Both operate through `mgb4_write_reg` on the `mgbdev->cmt` register block.

## Dependencies
It depends on MGB4 core state, VIN/VOUT structures, and register mapping helpers.

## Integration Points
VOUT sysfs/V4L2 timing changes call output frequency programming; VIN configuration uses input frequency range setup to align accepted timing windows.

## Risks
Lookup tables are hardware-calibrated constants; incorrect values can break video lock or output timing. Frequency search edge cases must keep indices within table bounds.

## Test/Build Signals
Runtime signals are stable output pixel clocks, valid input lock over configured ranges, and no CMT register write errors during format/timing changes.
