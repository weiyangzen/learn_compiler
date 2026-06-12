# Research: sources/linux/drivers/staging/media/atomisp/i2c/Kconfig

## Purpose
This file defines AtomISP-specific I2C camera sensor driver options.

## Important APIs/Data Structures
It defines `VIDEO_ATOMISP_OV2722` and `VIDEO_ATOMISP_GC2235`, both tristate options depending on `ACPI` and `I2C && VIDEO_DEV`.

## Control Flow
These options are sourced only when `VIDEO_ATOMISP` is enabled by the parent Kconfig. Selecting `VIDEO_ATOMISP_GC2235` builds the GC2235 sensor driver through the local Makefile.

## Dependencies
Both sensor options require ACPI, I2C, and V4L2 video device support, plus the parent AtomISP configuration context.

## Integration Points
The file integrates sensor-level V4L2 subdev drivers that currently work only with the AtomISP driver.

## Risks
The GC2235 help text refers to "OVT GC2235" even though GC2235 is a GalaxyCore sensor. The drivers are tightly coupled to AtomISP platform hooks and are not generic V4L2 sensor drivers.

## Test/Build Signals
Signals include the GC2235 option appearing under AtomISP sensor drivers and `atomisp-gc2235.o` building when selected.
