# Research: sources/linux/sound/soc/adi/axi-spdif.c

## Purpose
This file implements an ASoC CPU DAI driver for the Analog Devices AXI-SPDIF transmitter softcore. It provides stereo S16_LE playback through DMAengine and programs SPDIF clock and channel-status rate fields.

## Important APIs and Data Structures
- `struct axi_spdif` stores MMIO `regmap`, AXI and reference clocks, playback DMA data, and rational rate constraints.
- Register definitions cover control, status, TX FIFO, TX enable/data bits, clock divider field, and status rate encodings.
- DAI callbacks are `axi_spdif_startup()`, `shutdown()`, `trigger()`, `hw_params()`, and `axi_spdif_dai_probe()`.
- `axi_spdif_probe()` maps resources, initializes regmap and clocks, configures FIFO DMA data and rate constraints, and registers ASoC plus DMAengine PCM components.

## Control Flow
Probe allocates state, maps MMIO, gets and enables the AXI clock, points DMA at the TX FIFO, derives sample-rate constraints from the reference clock, and registers the component and PCM helper. Startup applies rate constraints, enables the reference clock, and sets `TXEN`. `hw_params()` writes the channel-status sample-rate code for common rates or "not indicated" for others, then updates the clock divider. Trigger toggles the `TXDATA` bit to start or pause data flow. Shutdown clears `TXEN` and disables the reference clock.

## Dependencies
The driver depends on OF platform matching, MMIO regmap, common clock framework, ASoC DAI/component APIs, and generic DMAengine PCM support.

## Integration Points
It binds compatible `"adi,axi-spdif-tx-1.00.a"` and registers a DAI named through the `axi-spdif` component. The DMAengine PCM layer uses the platform memory resource plus `AXI_SPDIF_REG_TX_FIFO` as the playback FIFO address.

## Risks
Only playback is supported. Rate status only has explicit encodings for 32 kHz, 44.1 kHz, and 48 kHz even though rational constraints may permit other rates. Divider computation depends on reference clock accuracy and can underflow or produce invalid hardware programming if a rate is not practically achievable.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_ADI_AXI_SPDIF`. Runtime signals include successful OF probe, DMA channel availability, stable reference-clock enablement during streams, and audible SPDIF output with correct channel-status rate for 32/44.1/48 kHz playback.
