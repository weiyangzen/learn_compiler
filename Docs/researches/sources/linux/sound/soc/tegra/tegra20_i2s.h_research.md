# Research: sources/linux/sound/soc/tegra/tegra20_i2s.h

## Purpose
This header defines the Tegra20 I2S register map, control/status/timing/FIFO bit fields, and private runtime state for the Tegra20 I2S driver.

## Important APIs and Data Structures
Register offsets include control, status, timing, FIFO scratch/control, PCM/network/TDM controls, and two FIFO data registers. Bit definitions cover FIFO enable directions, master mode, LRCK polarity, I2S/justified/DSP bit formats, word sizes, FIFO packing, interrupt/status flags, timing channel bit count, and FIFO attention levels.

`struct tegra20_i2s` stores the per-device DAI driver copy, I2S clock, playback and capture DMA data, regmap, and reset control.

## Control Flow
The header has no executable flow. The C file uses the constants in format setup, clock/timing programming, FIFO trigger control, DMA FIFO address selection, runtime resume cache synchronization, and regmap validation.

## Dependencies
The header includes `tegra_pcm.h` and relies on kernel declarations for clocks, reset controls, regmap, and DMA data through includers.

## Integration Points
It is private to `tegra20_i2s.c` and defines the hardware contract for DAI operations, PCM DMA setup, and regmap access policy.

## Risks
Bit-field encodings must match hardware for format, word size, and FIFO mode; errors produce wrong audio framing. FIFO1/FIFO2 direction constants must stay consistent with DMA setup and trigger code. The timing mask bounds `hw_params` validation.

## Test and Build Signals
Build signals are clean compilation of `tegra20_i2s.c`. Runtime signals include register writes matching selected DAI format and sample size, FIFO enable bits following trigger state, and DMA using the correct FIFO offsets.
