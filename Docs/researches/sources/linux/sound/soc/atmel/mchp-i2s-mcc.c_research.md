# Research: sources/linux/sound/soc/atmel/mchp-i2s-mcc.c

## Purpose
This file implements the ALSA SoC CPU DAI driver for the Microchip I2S Multi-Channel Controller. It exposes playback and capture streams with I2S, left-justified, and DSP_A/TDM operation, configures controller clocks and DMA burst sizes, and registers a DMAengine PCM platform for the memory-mapped data registers.

## Important APIs and Data Structures
- `struct mchp_i2s_mcc_dev` is the main per-device state: regmap, `pclk`/`gclk`, SoC capability data, playback/capture DMA descriptors, DAI format, requested sysclk/frame length/TDM settings, active channel count, and wait queues used when stopping streams.
- `struct mchp_i2s_mcc_soc_data` describes SoC variants, especially data pin pair count and FIFO availability.
- `mchp_i2s_mcc_dai_ops` provides `.set_sysclk`, `.set_bclk_ratio`, `.set_fmt`, `.set_tdm_slot`, `.startup`, `.hw_params`, `.trigger`, and `.hw_free`.
- The regmap configuration uses 32-bit registers through `MCHP_I2SMCC_VERSION`; most register access is direct through `regmap_read/write/update_bits`.

## Control Flow
Probe maps MMIO, creates the regmap, requests the IRQ, gets `pclk` and optional `gclk`, parses SoC data and `microchip,tdm-data-pair`, enables `pclk`, registers the component/DAI, sets DMA addresses to `THR` and `RHR`, and registers DMAengine PCM. DAI startup resets the IP when idle. `hw_params()` validates bus format, master/slave mode, channel count, TDM slots, PCM format, frame length, clock divisors, FIFO mode, and DMA chunk size before programming MRA/MRB. Trigger start enables TX/RX and controller clock, while stop disables TX/RX and enables ready interrupts so `hw_free()` can wait for data drain before disabling clocks.

## Dependencies
The driver depends on Linux ASoC core, DMAengine PCM, regmap over MMIO, platform resources, device tree matching, IRQ handling, and common clock framework APIs. It also relies on `lcm()` and clock rounding to derive usable MCLK/BCLK divisors.

## Integration Points
Device tree compatibles are `microchip,sam9x60-i2smcc` and `microchip,sama7g5-i2smcc`. Machine drivers bind this CPU DAI to codecs and may set DAI format, sysclk, BCLK ratio, and TDM slots. DMAengine uses the exported `snd_dmaengine_dai_dma_data` addresses and burst sizes.

## Risks
Clock-divider selection depends on `clk_round_rate()` behavior for both `pclk` and `gclk`; inaccurate clock providers can produce wrong audio rates. Duplex streams must use identical register setup if the controller is already running. Stop paths rely on ready interrupts and a 500 ms timeout, so missed IRQs can delay shutdown. FIFO and non-FIFO variants take different interrupt paths, increasing variant-specific regression risk.

## Test and Build Signals
Build coverage comes from compiling the ASoC Microchip I2S MCC driver and its device-tree enabled platform configuration. Runtime signals include probe logging of hardware version, successful DMAengine PCM registration, ALSA playback/capture at supported formats/rates, TDM slot validation, and absence of underrun/drain timeout warnings during start-stop cycles.
