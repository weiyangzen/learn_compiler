# Research: sources/linux/sound/soc/fsl/fsl_esai.c

## Purpose

`fsl_esai.c` implements the Freescale/NXP ESAI ALSA SoC CPU DAI driver. It handles ESAI register setup, clock division, TDM slot configuration, DMA parameters, IRQ diagnostics, underrun/overrun reset recovery, runtime PM, and ASoC component/DAI registration.

## Important APIs/Data Structures

- `struct fsl_esai_soc_data` carries SoC behavior such as whether to reset on xrun.
- `struct fsl_esai` stores DMA parameters, regmap, clocks, work item, SoC data, reset/trigger spinlock, FIFO depth, TDM slots/masks, channel counts, HCK/SCK rates, clock directions, synchronous mode, and device name.
- DAI ops: `fsl_esai_startup()`, `fsl_esai_trigger()`, `fsl_esai_hw_params()`, `fsl_esai_set_dai_sysclk()`, `fsl_esai_set_dai_fmt()`, `fsl_esai_set_dai_tdm_slot()`, and `fsl_esai_dai_probe()`.
- Clock helpers: `fsl_esai_divisor_cal()` computes PSR/PM/FP divider fields; `fsl_esai_set_bclk()` derives bit clock from HCK.
- Reset/stream helpers: `fsl_esai_hw_init()`, `fsl_esai_register_restore()`, `fsl_esai_trigger_start()`, `fsl_esai_trigger_stop()`, and `fsl_esai_hw_reset()`.
- Regmap callbacks classify readable, writable, and volatile ESAI registers.

## Control Flow

Probe allocates private data, maps the register resource, initializes regmap, gets clocks, requests the shared IRQ, reads FIFO depth and synchronous-mode properties, fills DMA addresses for ETDR/ERDR, initializes runtime PM, resets/enables the hardware, clears slot-mask registers, registers the PCM DMA platform, registers the DAI component, and initializes the reset work item.

Machine drivers configure DAI format, sysclk, and optional TDM slots before stream setup. `hw_params` computes slot width and bit clock, configures SCK dividers, word size, normal/network mode, FIFO reset/watermark/word-alignment fields, TX padding, and ESAI pin reset removal. Trigger start enables FIFO, primes TX with zero words, enables TX/RX pins in the hardware-specific order, programs slot masks, and enables exception interrupts. Trigger stop disables exception interrupts, TX/RX, slot masks, and FIFO.

The IRQ handler logs ESAI status. On TX underrun or RX overrun, SoCs with `reset_at_xrun` disable exception interrupts and schedule `fsl_esai_hw_reset()`, which saves FIFO state, stops both directions, resets the module, syncs regcache, clears personal resets, and restarts directions that were enabled.

## Dependencies

The driver depends on Linux clocks, regmap, IRQ, runtime PM, device tree, DMAengine PCM, and ASoC DAI/component APIs. It includes `fsl_esai.h` for register definitions and `imx-pcm.h` for i.MX PCM DMA platform registration.

## Integration Points

- Device tree compatibles include `fsl,imx35-esai`, `fsl,vf610-esai`, and `fsl,imx6ull-esai`.
- Optional clocks `extal`, `fsys`, and `spba` affect clock-provider modes and runtime PM behavior.
- `fsl,esai-synchronous` enables symmetric rate, channel, and sample-bit constraints and makes capture share TX timing.
- `fsl,fifo-depth` tunes FIFO watermark and DMA behavior.
- DMA params point to ETDR and ERDR and are installed into the DAI during probe.

## Risks

Clock divider selection rejects ratios outside ESAI hardware limits and only approximates within a small tolerance, so clock-tree changes can break supported audio rates. Trigger sequencing is hardware-sensitive and protects against channel swapping on multi-line transfers. Reset-on-xrun interacts with live trigger operations through a spinlock. Runtime PM relies on regcache restore after clocks are re-enabled. This snapshot shows duplicated tokens in `fsl_esai_set_dai_sysclk()`, `fsl_esai_hw_init()`, and probe error logging, which are clear build-syntax risks in this source copy.

## Test/Build Signals

Build coverage should include the ESAI driver, DMAengine PCM, runtime PM, and OF matching. Runtime signals include successful clock acquisition, clean IRQ registration, correct DAI format/sysclk acceptance, expected BCLK/HCK rates, no channel swapping during multi-pin playback/capture, clean stop/start after xrun reset, and suspend/resume preserving regmap state.
