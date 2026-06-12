# Research: sources/linux/sound/soc/sunxi/sun8i-codec.c

## Purpose
This file implements the digital ASoC codec driver for Allwinner A33 and A64-style internal codecs. It provides three AIF DAIs, digital mixers and muxes, clock/sample-rate management, register cache and runtime PM, optional legacy DAPM routes, and A64 headset/button jack detection.

## Important APIs and Data Structures
`struct sun8i_codec` is the central state object, holding the component, regmap, bus and module clocks, quirk data, three `struct sun8i_codec_aif` records, jack state, delayed work, IRQ data, mutex, and SYSCLK reference tracking. `struct sun8i_codec_quirks` selects bus clock, jack detection, legacy widgets, and LRCK inversion behavior.

Important DAI operations are `sun8i_codec_set_fmt()`, `sun8i_codec_set_tdm_slot()`, `sun8i_codec_startup()`, `sun8i_codec_hw_params()`, and `sun8i_codec_hw_free()`. DAPM is described by `sun8i_codec_dapm_widgets`, `sun8i_codec_dapm_routes`, optional legacy widgets/routes, and many mixer/mux controls. Jack support is centered on `sun8i_codec_jack_irq()`, `sun8i_codec_jack_work()`, and `sun8i_codec_component_set_jack()`.

## Control Flow
Probe allocates state, reads OF match quirks, initializes delayed jack work and the jack mutex, gets optional bus and required module clocks, maps registers, creates a flat cached regmap, enables runtime PM, and registers the component with all three DAIs.

DAI setup validates master/slave mode, data format, and inversion rules. AIF3 is restricted to master-mode DSP operation and borrows AIF2 clock generation. `hw_params` programs word size, LRCK and BCLK dividers, arbitrates the module clock rate with exclusive clock references, records stream state, and updates the hardware sample-rate field to the highest active AIF rate or a passthrough default. `hw_free` drops exclusive clock references when the last stream on an AIF closes.

Component probe optionally adds legacy analog-style widgets, selects PLL audio as the AIF clock source, selects AIF1 as SYSCLK parent, and writes a default sample rate. Jack detection programs HMIC thresholds and IRQ enables, uses delayed work to debounce insertion/removal and wait for HBIAS, then reports headphone, headset, and button events.

## Dependencies
The driver depends on platform devices, OF match data, MMIO regmap with cache, clocks, runtime PM, workqueues, IRQs, mutexes, ASoC DAI/component/DAPM APIs, jack reporting, and PCM parameter constraints.

## Integration Points
It matches `allwinner,sun8i-a33-codec` and `allwinner,sun50i-a64-codec`, registering platform driver `sun8i-codec`. Machine drivers connect to `sun8i-codec-aif1`, `sun8i-codec-aif2`, and `sun8i-codec-aif3`; the analog codec component supplies separate analog DAPM endpoints. A64 jack detection integrates through the component `.set_jack` callback and the platform IRQ.

## Risks
AIF2 and AIF3 share clock generation and must use compatible sample and bit rates when both are open. Clock-rate exclusivity and manual `sysclk_refcnt` tracking require balanced `hw_params` and `hw_free` calls. LRCK inversion is quirk-dependent and can break boards if the wrong compatible is used. Jack detection is timing-sensitive, with HBIAS stabilization and debounced HMIC samples. Register cache and runtime PM require a valid bus clock on SoCs that advertise one.

## Test and Build Signals
Build signals are successful compilation with ASoC, regmap, clocks, runtime PM, and jack support. Runtime signals include all three DAIs registering, valid playback/capture for supported rates and formats, correct rejection of incompatible AIF2/AIF3 use, regcache sync after runtime resume, optional legacy DAPM routes on A33, and headphone/headset/button reports on A64 with IRQ-driven jack detection.
