# Research: sources/linux/sound/soc/sunxi/sun4i-codec.c

## Purpose

This file implements the Allwinner A10-family internal audio codec driver and several related SoC variants. It provides codec DAI operations, DMA setup, digital and analog DAPM controls for multiple hardware generations, machine-card construction, optional speaker/headphone GPIO integration, and SoC-specific quirks for register layout and routing.

## Important APIs/data structures

- `struct sun4i_codec` is the runtime device state: device/regmap, APB and module clocks, reset, optional PA and headphone-detect GPIOs, regmap fields for ADC/DAC FIFO control, and playback/capture DMA data.
- The DAI operation set `sun4i_codec_dai_ops` implements `startup`, `shutdown`, `trigger`, `hw_params`, and `prepare`.
- `sun4i_codec_dai` is the actual codec DAI named `Codec`; `dummy_cpu_dai` is a local CPU DAI used for the internally wired machine link.
- Component drivers include `sun4i_codec_codec`, `sun7i_codec_codec`, `sun6i_codec_codec`, `sun8i_a23_codec_codec`, `sun50i_h616_codec_codec`, and `suniv_codec_codec`.
- Card creation helpers such as `sun4i_codec_create_card()`, `sun6i_codec_create_card()`, `sun8i_a23_codec_create_card()`, `sun8i_h3_codec_create_card()`, `sun8i_v3s_codec_create_card()`, `sun50i_h616_codec_create_card()`, and `suniv_codec_create_card()` assemble DAI links, DAPM widgets, routes, aux devices, and audio-routing parsing.
- `struct sun4i_codec_quirks` selects regmap config, component driver, card factory, FIFO reg_fields, DMA FIFO offsets, reset requirement, playback-only behavior, and DMA burst size.

## Control flow

Probe allocates `sun4i_codec`, maps MMIO, selects quirks from the OF compatible, initializes regmap, gets the always-enabled APB clock and module clock, deasserts reset when required, gets optional PA and headphone-detect GPIOs, allocates regmap fields for ADC/DAC FIFO control, fills DMA FIFO addresses and burst widths, registers the codec component, registers the dummy CPU component, registers DMA engine PCM, creates the SoC-specific `snd_soc_card`, stores driver data on the card, and registers the card.

During PCM startup the module clock is prepared and a DAC DRQ clear-count threshold is set. `hw_params` chooses a 22.5792 MHz or 24.576 MHz module clock family from the sample rate, maps the sample rate to the hardware rate code, and programs capture or playback FIFO fields. Playback/capture `prepare` flushes FIFO state and sets trigger levels; playback also selects FIR behavior and underrun behavior. `trigger` enables or disables ADC/DAC DMA request bits according to stream direction. Shutdown disables the module clock. Remove unregisters the ALSA card.

DAPM/control flow varies by SoC. A10/A20 use in-file analog widgets and routes; sun6i/suniv expose richer mixer, ADC, DAC, headphone, line-out, and mic paths; sun8i variants bridge to an external analog-control auxiliary device; H616 is playback-only and builds a line-out/speaker-oriented card.

## Dependencies

The driver depends on ALSA SoC core, DAPM, TLV controls, DMA engine PCM, regmap MMIO/fields, common clocks, optional reset controller, GPIO descriptors, OF matching/properties, and kernel platform-driver infrastructure.

## Integration points

- OF compatibles include `allwinner,sun4i-a10-codec`, `sun6i-a31-codec`, `sun7i-a20-codec`, `sun8i-a23-codec`, `sun8i-h3-codec`, `sun8i-v3s-codec`, `sun50i-h616-codec`, and `suniv-f1c100s-codec`.
- Required clocks are `apb` and `codec`; some variants require reset.
- Optional GPIOs are `allwinner,pa` for speaker amplifier control and `hp-det` for headphone jack detection.
- Sun8i-style cards require an `allwinner,codec-analog-controls` phandle to an analog-control component.
- The driver registers both a codec component/DAI and a dummy CPU component/DAI, then links them through an internal DAI link named `cdc`.
- Device-tree `allwinner,audio-routing` is parsed for routed cards.

## Risks

- The file covers many SoCs with different register offsets; incorrect `sun4i_codec_quirks` entries can misaddress FIFOs, regmap fields, or DMA data registers.
- H616 is playback-only, but the quirk structure has a `playback_only` field; any mismatch between DAI/card capability and DMA setup can expose unusable capture paths.
- Several comments mark undocumented or TODO behavior, especially around microphone gain/tuning and shared sun8i component definitions.
- The PA speaker event inserts a 700 ms delay after enabling the GPIO; this is intentional pop/noise mitigation but affects perceived latency.
- Card and component registration are split inside one platform device, so driver-data ownership is important: DAI callbacks retrieve state through the card.
- The static `aux_dev` and static headphone jack objects are shared at file scope, which is typical for this driver but requires care if multiple instances are ever present.

## Test/build signals

Build should succeed when `CONFIG_SND_SUN4I_CODEC` selects DMA engine PCM and MMIO regmap support. Runtime signals include clean probe for each compatible, successful ALSA card registration with the expected card name, valid DMA playback and capture where supported, correct clock rates for 44.1 kHz and 48 kHz families, functioning DAPM routes from `allwinner,audio-routing`, PA GPIO toggling, and headphone jack reporting when `hp-det` is present.
