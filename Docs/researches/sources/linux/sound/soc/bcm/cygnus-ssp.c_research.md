# Research: sources/linux/sound/soc/bcm/cygnus-ssp.c

## Purpose
This file is the Broadcom Cygnus SSP/I2S/SPDIF ASoC CPU DAI driver. It maps audio hardware resources, parses child DT nodes into active DAIs, initializes port registers, manages clocks and stream enablement, configures DAI formats and TDM slots, handles suspend/resume clock restoration, and registers the companion Cygnus PCM platform.

## Important APIs and Data Structures
The driver defines many register offsets and bit fields for audio buffer control, I2S output, I2S input, SPDIF, and PLL programming. `INIT_SSP_REGS()` maps logical port numbers to register offsets for the three TDM/I2S ports.

`struct pll_macro_entry` maps supported master clock frequencies to PLL output channels. `pll_predef_mclk` is the accepted MCLK table. `cygnus_rate_constraint` limits rates to an explicit set from 8 kHz through 384 kHz. DAI definitions are built from `cygnus_ssp_dai_info` for three TDM/I2S-capable ports and `cygnus_spdif_dai_info` for the SPDIF playback-only port.

Important callbacks include `cygnus_ssp_startup()`, `cygnus_ssp_shutdown()`, `cygnus_ssp_hw_params()`, `cygnus_ssp_set_fmt()`, `cygnus_ssp_set_sysclk()`, `cygnus_set_dai_tdm_slot()`, and `cygnus_ssp_trigger()`. The exported helper `cygnus_ssp_set_custom_fsync_width()` lets machine code set a custom TDM frame-sync width before format setup.

## Control Flow
Probe allocates `struct cygnus_audio`, maps `aud` and `i2s_in` resources, tristates output pins, validates child-node count, parses each available child node, registers the selected DAI array, retrieves the IRQ, initializes three audio clocks, and calls `cygnus_soc_platform_register()`.

Child-node parsing reads `reg` to select port 0, 1, 2, or 3. Ports 0 to 2 are TDM/I2S ports with `INIT_SSP_REGS()`, while port 3 is SPDIF with a narrower register subset. `audio_ssp_init_portregs()` configures source/destination group IDs, FCI IDs, FIFO behavior, capture stream grouping, SPDIF dither/stream fields, and output enable bits.

At stream startup the DAI stores its `cygnus_aio_port` in DMA data and marks playback or capture clock intent. `set_sysclk` validates and sets an MCLK through the PLL channel table, records `aio->mclk`, and writes the PLL clock select. `set_fmt` handles master/slave selection, I2S versus DSP_A/DSP_B mode, frame-sync width, input/output config registers, and clock pin output enable state. `set_tdm_slot` validates equal TX/RX masks, even active slots up to 16, slot width 16 or 32, and legal frame sizes, then programs valid-slot and bits-per-slot fields on capture and playback sides.

`hw_params` validates mode and format, sets playback or capture bit resolution fields, records LRCLK from the sample rate, and programs clocks for master mode. `trigger` enables or disables the source/destination hardware path for playback or capture and maintains the `active_ports` count. Suspend/resume walk all component DAIs and disable or re-enable active non-slave PLL clocks based on `clk_trace`.

## Dependencies
The file depends on Linux clock, platform, OF child-node parsing, MMIO, and ALSA ASoC DAI APIs. It includes `cygnus-ssp.h` for shared state, constants, and the PCM platform registration API. It also depends on the companion `cygnus-pcm.c` implementation for `cygnus_soc_platform_register()` and `cygnus_soc_platform_unregister()`.

## Integration Points
Device tree must provide the `"brcm,cygnus-audio"` compatible, named MMIO resources `"aud"` and `"i2s_in"`, child nodes with `reg` values 0 through 3, an IRQ, and clocks named `ch0_audio`, `ch1_audio`, and `ch2_audio`. Machine drivers bind to DAI names such as `cygnus-ssp0` and `cygnus-spdif`. The PCM platform uses the `cygnus_aio_port` stored in DAI DMA data and the shared `cygnus_audio` object initialized here.

## Risks
Clock selection is constrained to hard-coded MCLK values and ratio checks; unsupported but electrically valid rates will fail. `parse_ssp_child_node()` uses a local `ssp_regs[3]` scratch array but copies values into `aio->regs`, so it is safe, yet the pattern is easy to misread. `active_ports` is incremented/decremented on trigger without visible locking. Clock enable tracking allows playback and capture to enable the same PLL channel separately; shutdown/suspend paths must stay balanced. SPDIF is treated as I2S mode for parts of the code, so format assumptions for SPDIF machine links require care.

## Test and Build Signals
Build signals include successful compilation with `cygnus-pcm.c` and availability of common clock and OF APIs. Runtime signals include probe finding resources and child nodes, successful DAI and PCM registration, valid `set_fmt`/`set_sysclk`/`hw_params` sequences, stable stream start/stop without clock imbalance warnings, and working period interrupts from the companion PCM driver for each active port.
