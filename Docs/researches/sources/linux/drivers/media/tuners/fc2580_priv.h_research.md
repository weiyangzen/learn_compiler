# Research: sources/linux/drivers/media/tuners/fc2580_priv.h

## Purpose
Defines private FC2580 state and lookup tables for initialization, PLL, IF filters, and frequency-specific register values.

## Important APIs/Data Structures
Contains `struct fc2580_reg_val`, `fc2580_init_reg_vals`, `struct fc2580_pll`, `fc2580_pll_lut`, `struct fc2580_if_filter`, `fc2580_if_filter_lut`, `struct fc2580_freq_regs`, `fc2580_freq_regs_lut`, and `struct fc2580_dev` with client, regmap, subdev, active flag, cached frequency/bandwidth, and V4L2 controls.

## Control Flow
No code executes here. `fc2580_init` writes `fc2580_init_reg_vals`; `fc2580_set_params` selects PLL and frequency rows by threshold and uses IF filter rows by requested bandwidth.

## Dependencies
Includes the public FC2580 header, V4L2 control/subdev headers, regmap, and math64 helpers.

## Integration Points
Included by `fc2580.c` only. It provides the hardware data backing both DVB tuning and V4L2 RF-control paths.

## Risks
Frequency table rows use `0xff` as a don't-care sentinel, so code must not treat it as a normal register value. Threshold ordering is significant for PLL, IF, and frequency-specific tables.

## Test/Build Signals
Compile coverage verifies table and state declarations. Runtime tuning over each threshold range and bandwidth setting exercises the lookup data.
