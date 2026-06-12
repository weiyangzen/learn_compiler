# Research: sources/linux/sound/soc/adi/axi-i2s.c

## Purpose
This file implements an ASoC CPU DAI driver for the Analog Devices AXI-I2S softcore. It exposes playback and/or capture depending on device-tree DMA names, configures clocks and frame format, and registers a DMAengine-backed PCM interface.

## Important APIs and Data Structures
- `struct axi_i2s` stores MMIO `regmap`, AXI and reference clocks, capture/playback capability flags, DMA data, and rational rate constraints.
- Register definitions cover reset, control, clock control, status, and RX/TX FIFO offsets.
- DAI callbacks are `axi_i2s_startup()`, `shutdown()`, `trigger()`, `hw_params()`, and `axi_i2s_dai_probe()`.
- `axi_i2s_parse_of()` detects `"rx"` and `"tx"` entries in `dma-names`.
- `axi_i2s_probe()` maps resources, initializes regmap and clocks, configures DAI stream capabilities, resets the core, and registers the component and DMAengine PCM.

## Control Flow
Probe allocates state, parses the device tree for playback/capture support, maps the MMIO region, enables the AXI clock, populates stream capabilities and FIFO DMA addresses, computes allowed rates from the reference clock, issues a global reset, then registers the ASoC component and DMAengine PCM. On stream startup, it resets the relevant FIFO, installs rate constraints, and enables the reference clock. `hw_params()` computes bit clock divisors for a fixed 64-bit I2S frame. Trigger toggles the TX or RX enable bit. Shutdown disables the reference clock, and remove disables the AXI clock.

## Dependencies
The driver depends on OF platform binding, MMIO regmap, common clock framework, ASoC DAI/component APIs, and generic DMAengine PCM support selected by Kconfig.

## Integration Points
It binds device-tree nodes compatible with `"adi,axi-i2s-1.00.a"`. DMAengine integration uses FIFO addresses derived from the platform resource start plus RX/TX FIFO offsets. Machine drivers can link against the registered `axi-i2s` DAI component.

## Risks
The global `axi_i2s_dai` template is mutated in probe based on per-device capabilities, which is fragile if multiple instances with different stream directions are present. Clock divisor calculations assume a fixed 64-bit frame and do not validate every impossible clock/rate combination beyond rational constraints. Missing or misspelled `dma-names` can register a DAI with no stream directions.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_ADI_AXI_I2S`, `REGMAP_MMIO`, and DMAengine PCM support. Runtime signals include successful probe logging of capture/playback enablement, valid DMA channel binding for `rx` and `tx`, correct clock enable/disable balance, and successful playback/capture at constrained sample rates.
