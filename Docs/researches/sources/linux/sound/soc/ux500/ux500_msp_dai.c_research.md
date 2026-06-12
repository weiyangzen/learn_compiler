# Research: sources/linux/sound/soc/ux500/ux500_msp_dai.c

## Purpose

`ux500_msp_dai.c` implements the ASoC DAI-facing driver for Ux500 MSP I2S/PCM controllers. It converts ALSA DAI format, TDM slot, sysclk, and hw_params requests into `struct ux500_msp_config`, manages regulators/clocks/QoS, registers the DAI component, and attaches the dmaengine PCM platform.

## Important APIs/Data Structures

- `struct ux500_msp_i2s_drvdata` from the header stores MSP hardware state, clocks, regulator, format, slot masks, and master clock.
- `setup_msp_config()` builds the low-level MSP configuration for I2S, DSP_A, and DSP_B modes.
- `ux500_msp_dai_ops[]` supplies DAI callbacks: probe, set_sysclk, set_fmt, set_tdm_slot, startup, shutdown, prepare, trigger, and hw_params.
- `ux500_msp_dai_drv` describes playback/capture ranges: 1-8 channels, 8/16/44.1/48 kHz, S16_LE.
- `ux500_msp_drv_probe()` wires regulator, clocks, low-level MSP state, component registration, and PCM platform registration.

## Control Flow

Platform probe allocates defaults, gets the `v-ape` regulator and clocks, adds a PRCMU QoS requirement, initializes the low-level MSP register object, registers the ASoC component/DAI, then registers the PCM platform.

At stream startup, the driver enables the regulator and clocks. `hw_params()` constrains ALSA channels based on I2S versus DSP/TDM mode. `prepare()` builds an MSP config, opens the low-level MSP block, and raises PRCMU APE OPP to 100 percent when MSP-generated bit clock exceeds 19.2 MHz. `trigger()` delegates start/stop to `ux500_msp_i2s_trigger()`. Shutdown closes the MSP direction, disables clocks/regulator, and drops OPP back to 50 percent when needed.

## Dependencies

The driver depends on Linux platform, clock, regulator, OF, PRCMU QoS, ALSA SoC DAI, and dmaengine PCM APIs. It depends on `ux500_msp_i2s.c` for register-level open/close/trigger/init functions and on `ux500_pcm.c` for PCM platform registration.

## Integration Points

Machine code such as `mop500_ab8500.c` sets DAI format, TDM slots, and sysclk values consumed here. The DAI probe allocates DMA address/burst metadata for dmaengine PCM using the MSP data register address from `ux500_msp_i2s_init_msp()`. Device-tree matching uses `stericsson,ux500-msp-i2s`.

## Risks

`prepare()` calls `setup_msp_config()` without checking its return value, so unsupported format/rate errors may be lost before `ux500_msp_i2s_open()` sees the config. QoS requirement strings differ between add/remove/update paths (`pdev->name`, `ux500-msp-i2s`, and `ux500_msp_i2s`), which can make constraint cleanup fragile. TDM channel constraints depend on masks set by a machine driver before `hw_params()`.

## Test/Build Signals

Build requires the MSP composite object to link with `ux500_msp_i2s.o` and `ux500_pcm.o` symbols. Runtime signals include successful regulator/clock acquisition, DAI registration, dmaengine PCM registration, valid DAI format/TDM setup from the machine driver, ALSA channel constraints matching TDM masks, and start/stop toggling MSP TX/RX without clock or regulator leaks.
