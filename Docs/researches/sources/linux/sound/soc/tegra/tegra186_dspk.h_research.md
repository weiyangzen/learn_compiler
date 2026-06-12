# Research: sources/linux/sound/soc/tegra/tegra186_dspk.h

## Purpose
This header defines Tegra186 DSPK register offsets, core-control bit fields, FIFO/clock constants, enum values, and private runtime state.

## Important APIs and Data Structures
Register definitions cover RX status/interrupt/CIF registers, enable/reset/clock-gate/status registers, and core/codec control registers. Field masks cover channel select, OSR, and LR select polarity. Constants define the RX FIFO depth, base OSR factor, and DSPK interface clock ratio.

Enums `tegra_dspk_osr`, `tegra_dspk_ch_sel`, and `tegra_dspk_lrsel` encode user-selectable over-sampling, channel selection, and LR polarity. `struct tegra186_dspk` stores control state, the DSPK clock, and the regmap.

## Control Flow
There is no executable flow in the header. `tegra186_dspk.c` uses these definitions in control callbacks, CIF setup, clock-rate calculation, register validation, and hardware programming.

## Dependencies
The header depends on `struct clk` and `struct regmap` declarations being available through includers. It is private to the Tegra DSPK driver.

## Integration Points
The enum ordering is exposed indirectly through ALSA enum controls. Register and bit-field constants are consumed by regmap callbacks, DAPM widgets, and `hw_params` core-control writes.

## Risks
Enum ordering must match both UI text arrays and hardware encoding. Incorrect clock-ratio or OSR constants would program the wrong PDM output clock. Register masks must stay aligned with hardware documentation because writes combine several fields in one update.

## Test and Build Signals
Build signals are clean compilation of `tegra186_dspk.c`. Runtime signals include correct ALSA control value mapping, successful writes to core control fields, and DSPK clock rates matching selected OSR and sample rate.
