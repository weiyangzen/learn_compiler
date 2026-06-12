# Research: sources/linux/sound/soc/tegra/tegra20_ac97.h

## Purpose
This header defines the Tegra20 AC97 controller register map, command/status/FIFO bit fields, and private runtime state for the AC97 platform driver.

## Important APIs and Data Structures
Register offsets include control, command, status, FIFO scratch/control, TX FIFO, and RX FIFO. Bit definitions describe stream enables, codec reset bits, command address/data/busy fields, codec status fields, and FIFO interrupt/status/force-empty controls.

`struct tegra20_ac97` stores the AC97 clock, playback and capture DMA data, controller reset, regmap, and codec reset/sync GPIO descriptors.

## Control Flow
The header contains no executable code. The implementation uses the register definitions for codec command transactions, reset/status polling, stream trigger control, DMA FIFO addresses, and regmap access classification.

## Dependencies
The header includes `tegra_pcm.h` for Tegra PCM integration and relies on kernel declarations for clocks, resets, regmap, GPIO descriptors, and DMA data through includers.

## Integration Points
The structure and constants are private to `tegra20_ac97.c`, but they define the hardware contract for AC97 codec bus callbacks and DAI stream control.

## Risks
Wrong command bit shifts or masks can cause AC97 codec register reads and writes to address the wrong codec register. FIFO status/control bits affect DMA service and underrun/overrun handling. The private state layout must match all users in the C file.

## Test and Build Signals
Build signals are clean compilation of `tegra20_ac97.c`. Runtime signals include correct AC97 command/status transactions, DMA using the TX/RX FIFO offsets, and stream enable bits matching trigger state.
