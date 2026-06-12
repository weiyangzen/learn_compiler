# Research: sources/linux/sound/soc/ti/omap-dmic.c

## Purpose
This is the OMAP digital microphone controller ASoC CPU DAI driver. It exposes a capture-only DAI for 2/4/6 channel 24-bit data in 32-bit samples at 96 kHz or 192 kHz, programs DMIC clocks/dividers, and registers an sDMA-backed PCM platform.

## Important APIs/Data Structures
`struct omap_dmic` contains MMIO base, functional clock, PM QoS request, selected input/output clock frequencies, divider, enabled channel mask, FIFO threshold, active flag, mutex, and DMA metadata. DAI operations include startup, shutdown, hw_params, prepare, trigger, and set_sysclk. Register names and bit definitions come from `omap-dmic.h`.

## Control Flow
Platform probe allocates state, gets the `fck` clock, derives DMA address from the `dma` resource, maps the `mpu` resource, registers the ASoC component/DAI, then registers sDMA with the `up_link` channel. DAI probe enables runtime PM, clears the controller, initializes threshold, and sets DMA data. Startup enforces single active use. `set_sysclk` selects the parent functional clock or output clock. `hw_params` validates divider and channel count, sets DMA burst size, and calculates latency. Prepare writes FIFO, format, polarity, and divider. Trigger starts or stops DMA request generation and channel enable bits.

## Dependencies
The file depends on ASoC DAI/component APIs, DMAengine PCM, runtime PM, clock APIs, CPU latency QoS, MMIO helpers, `omap-dmic.h`, and `sdma-pcm.h`.

## Integration Points
Machine drivers call `snd_soc_dai_set_sysclk()` with DMIC clock IDs defined in `omap-dmic.h`. The DMA channel name is `up_link`. OF binding uses compatible `ti,omap4-dmic` and named resources `dma` and `mpu`.

## Risks
Clock combinations are narrowly validated; 192 kHz only works with 19.2 MHz input and 3.84 MHz output. Reparenting while active and enabled is rejected. Shutdown removes a PM QoS request unconditionally, so correctness depends on the QoS API tolerating inactive removal. Unsupported trigger commands are ignored rather than rejected.

## Test/Build Signals
Build signals include successful references to `sdma_pcm_platform_register()` and DMIC register macros. Runtime signals include errors for invalid input/output frequencies, missing resources, no valid divider, and `-EBUSY` when a second stream attempts to start.
