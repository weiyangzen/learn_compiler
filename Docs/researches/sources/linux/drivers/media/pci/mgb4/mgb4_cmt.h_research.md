# Research: sources/linux/drivers/media/pci/mgb4/mgb4_cmt.h

## Purpose
`mgb4_cmt.h` declares clock-management helper functions for MGB4 VIN and VOUT devices.

## Important APIs/Data Structures
It declares `mgb4_cmt_set_vout_freq(struct mgb4_vout_dev *, unsigned int)` and `mgb4_cmt_set_vin_freq_range(struct mgb4_vin_dev *, unsigned int, unsigned int)`. The functions operate on per-channel video devices linked to the shared CMT register map.

## Control Flow
The API is called when output timing or input accepted frequency range changes. It writes FPGA CMT programming through the implementation in `mgb4_cmt.c`.

## Dependencies
It depends on `struct mgb4_vin_dev` and `struct mgb4_vout_dev` declarations from the VIN/VOUT headers.

## Integration Points
Used by video device setup and sysfs/timing paths to keep FPGA clocking aligned with V4L2-visible settings.

## Risks
Callers must ensure the CMT register block is mapped and the target video device is initialized before calling.

## Test/Build Signals
Compile-time signal is linkage with `mgb4_cmt.c`; runtime signal is correct clock changes when video timings or frequency ranges are updated.
