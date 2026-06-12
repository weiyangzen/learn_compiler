# Research: sources/linux/sound/soc/sunxi/sun4i-spdif.c

## Purpose

This file implements the Allwinner Sunxi S/PDIF transmit CPU DAI driver. It configures S/PDIF TX clocks, FIFO/DMA behavior, channel-status controls, SoC-specific FIFO/reset quirks, runtime PM, and platform registration for A10 through H6/A523-style hardware.

## Important APIs/data structures

- Register definitions cover control, TX/RX config, FIFOs, FIFO control/status, interrupts, counters, and channel status registers.
- `struct sun4i_spdif_quirks` stores TX FIFO offset, reset requirement, TX FIFO flush bit, MCLK multiplier, and optional TX clock name.
- `struct sun4i_spdif_dev` stores platform device, clocks, reset, copied CPU DAI driver, regmap, TX DMA parameters, quirks, and a spinlock for channel-status updates.
- `sun4i_spdif_dai_ops` implements DAI probe, startup, trigger, and `hw_params`.
- `sun4i_spdif_controls` exposes IEC958 playback mask/default controls backed by TX channel-status registers.
- Quirk instances cover A10, A31, H3, H6/H616, and A523.

## Control flow

Probe allocates host state, copies the base DAI driver and gives it a device-specific name, maps MMIO, selects quirks from OF match data, initializes regmap, gets `apb` and TX/module clocks, fills TX DMA FIFO address and defaults, deasserts reset when required, registers the component/DAI, enables runtime PM, and registers DMA engine PCM.

Runtime resume enables the S/PDIF clock and APB clock; runtime suspend disables both. Startup rejects non-playback streams and resets/configures the hardware by soft-resetting the block, flushing the TX FIFO, selecting MSB-valid FIFO format, and clearing the TX counter. `hw_params` validates channel count and PCM format, sets DMA bus width, selects 22.5792 MHz or 24.576 MHz clock families, applies the SoC MCLK multiplier, programs the TX clock, derives the TX ratio from sample rate, and writes TXCFG including channel-status mode. `trigger` turns TX, TX DRQ, and global enable on or off. IEC958 control get/put reads and writes TXCHSTA registers under the spinlock and mirrors the non-audio bit into TXCFG.

## Dependencies

The driver depends on ALSA SoC, ALSA IEC958 definitions, DMA engine PCM, common clock framework, regmap MMIO, optional reset controller, OF matching, runtime PM, and platform-driver infrastructure.

## Integration points

- OF compatibles include `allwinner,sun4i-a10-spdif`, `sun6i-a31-spdif`, `sun8i-h3-spdif`, `sun50i-h6-spdif`, `sun50i-h616-spdif`, and `sun55i-a523-spdif`.
- Required clocks are `apb` and either `spdif` or a quirk-specified clock such as `tx`.
- DMA playback uses the quirk-selected TX FIFO register offset.
- ALSA machine drivers consume the DAI named per device, while userspace can read/write IEC958 playback channel status.

## Risks

- The driver is playback-only even though register definitions include RX-related fields; startup and trigger reject capture streams.
- Clock programming accepts only specific sample-rate families; unsupported rates fail in `hw_params`.
- H3 uses an MCLK multiplier of 4, so divider/rate calculations are quirk-sensitive.
- A523 uses a split TX clock name; device-tree clock naming must match the quirk.
- Channel-status writes update both TXCHSTA registers and the non-audio mode bit; inconsistent updates would advertise wrong IEC958 stream metadata.
- Runtime PM fallback path manually resumes hardware if runtime PM is disabled, so error cleanup must keep clocks balanced.

## Test/build signals

Build should succeed when `CONFIG_SND_SUN4I_SPDIF` selects DMA engine PCM and MMIO regmap support. Runtime validation should include probe for each compatible, playback startup/stop, IEC958 control read/write, S16/S20_3LE/S24/S32 formats, mono and stereo playback, raw 4-channel non-audio mode if expected by users, clock rates for 44.1 kHz and 48 kHz families, and runtime suspend/resume clock balancing.
