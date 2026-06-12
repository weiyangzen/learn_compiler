# Research: sources/linux/sound/soc/tegra/tegra20_spdif.h

## Purpose
This header defines the Tegra20 SPDIF register map, control/status/FIFO/channel-status/user-data bit fields, packed/raw data layouts, and private runtime state used by the SPDIF driver.

## Important APIs and Data Structures
Register offsets cover control, status, strobe control, data FIFO control/status, data in/out, RX/TX channel-status banks, RX user status, and TX user data. Bit definitions cover RX/TX enable, channel/user/status interrupts, FIFO queue enables/status, loopback, packed mode, bit modes, strobe timing, FIFO attention levels, FIFO counts, and raw/packed data layouts.

`struct tegra20_spdif` stores the output clock, playback DMA data, regmap, and reset control.

## Control Flow
The header has no executable flow. `tegra20_spdif.c` uses these definitions for `hw_params` packing and clock setup, trigger TX enable, DMA FIFO address selection, runtime PM register cache restore, and regmap readable/writeable/volatile/precious classification.

## Dependencies
The header includes `tegra_pcm.h` and relies on kernel declarations for clocks, reset controls, regmap, and DMA data through includers.

## Integration Points
It is private to the Tegra20 SPDIF implementation, but the constants define the hardware-level contract for the ASoC DAI and DMAEngine PCM integration.

## Risks
Some FIFO count masks reference unprefixed macro names in their expression bodies, so compile coverage is important if those specific masks are used. SPDIF raw/packed layout definitions must match hardware or channel/user/status bits can be misplaced. Capture-side definitions exist although the C driver exposes playback only.

## Test and Build Signals
Build signals are clean compilation of `tegra20_spdif.c`. Runtime signals include correct writes to control and FIFO CSR registers, DMA using `TEGRA20_SPDIF_DATA_OUT`, and channel/status/user-data registers treated correctly by regmap volatility and precious policies.
