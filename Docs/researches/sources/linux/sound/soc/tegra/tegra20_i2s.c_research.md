# Research: sources/linux/sound/soc/tegra/tegra20_i2s.c

## Purpose
This file implements the Tegra20 I2S ASoC CPU DAI driver. It configures I2S formats, clocks, timing, FIFO behavior, playback/capture DMA, runtime PM reset/clock sequencing, and optional fixed-parent-rate sample-rate filtering.

## Important APIs and Data Structures
Runtime state is `struct tegra20_i2s` from `tegra20_i2s.h`, including the copied DAI driver, I2S clock, DMA data, regmap, and reset control. DAI operations are `tegra20_i2s_set_fmt()`, `tegra20_i2s_hw_params()`, `tegra20_i2s_trigger()`, `tegra20_i2s_startup()`, and `tegra20_i2s_probe()`.

The regmap callbacks mark control/status/timing/FIFO registers accessible, with FIFO registers marked precious and status/FIFO registers volatile.

## Control Flow
Probe allocates state, copies the DAI template and names it from the device, gets reset and clock resources, maps registers, creates regmap, records FIFO DMA addresses, enables runtime PM, registers the component/DAI, and registers the Tegra PCM platform.

Runtime resume asserts reset, enables the I2S clock, deasserts reset, exits cache-only mode, marks the cache dirty, and syncs registers. `set_fmt` validates normal polarity, master/slave role, and I2S/right-justified/left-justified/DSP format selection. `hw_params` programs sample size, packed FIFO format, sets the I2S clock to sample-rate times channels times sample-size times two, writes timing bit count, and configures FIFO attention levels. Trigger toggles FIFO1 for playback and FIFO2 for capture.

## Dependencies
The driver depends on platform MMIO, clocks, reset controls, runtime PM, regmap, ASoC, DMAEngine PCM data structures, PCM params, device properties, and Tegra PCM platform helpers.

## Integration Points
It matches `nvidia,tegra20-i2s` and registers a DAI named after the platform device. DMA uses FIFO1 for playback and FIFO2 for capture. The optional `nvidia,fixed-parent-rate` property adds a hardware rule limiting rates to those divisible from the current parent clock.

## Risks
Only normal bit/frame polarity is accepted. The DAI template advertises 16-bit formats, while `hw_params` also handles 24-bit and 32-bit formats, so advertised capabilities and code paths should be checked together. Clock calculation assumes the Tegra hardware-required final factor of two. Fixed-parent-rate filtering depends on the parent clock being readable and audio-PLL-like.

## Test and Build Signals
Build signals include successful compilation with Tegra PCM support. Runtime signals include probe with clock/reset/MMIO resources, runtime PM resume restoring cached registers, valid master/slave format programming, playback and capture DMA from the expected FIFOs, correct clock/timing values for supported rates, and fixed-parent-rate constraints filtering impossible sample rates.
