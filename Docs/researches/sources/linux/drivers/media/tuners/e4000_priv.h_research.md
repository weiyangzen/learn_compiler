# Research: sources/linux/drivers/media/tuners/e4000_priv.h

## Purpose
Defines private E4000 driver state and lookup tables used by the implementation. It captures register programming constants for PLL, LNA filter, band selection, IF filter, and IF gain.

## Important APIs/Data Structures
Important types are `struct e4000_dev`, `struct e4000_pll`, `struct e4000_lna_filter`, `struct e4000_band`, `struct e4000_if_filter`, and `struct e4000_if_gain`. `struct e4000_dev` stores the I2C client, regmap, subdev, frontend, current frequency/bandwidth, V4L2 control handler, and bandwidth controls. Static LUTs define frequency thresholds and register values.

## Control Flow
The header does not execute code, but its tables drive `e4000_set_params`: the implementation selects the first matching threshold entry and converts current frequency/bandwidth into register writes.

## Dependencies
Includes `e4000.h`, math64 helpers, V4L2 controls/subdev headers, and regmap. It is private to the E4000 implementation.

## Integration Points
Consumed by `e4000.c` for all state access and tuning calculations. It also embeds the V4L2 subdev inside private state so generic subdev callbacks can recover the tuner object.

## Risks
Lookup table values directly affect RF tuning and filter response. Changing struct fields can break `container_of` assumptions in subdev/control callbacks. Frequency thresholds must be ordered correctly because the code scans them linearly.

## Test/Build Signals
Build validates all table initializers and struct users. Runtime signals include correct PLL/filter register values across low, mid, and high frequency bands and stable V4L2 control behavior for bandwidth and gains.
