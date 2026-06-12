# Research: sources/linux/sound/soc/img/img-parallel-out.c

## Purpose
This file implements an IMG parallel audio output controller as an ASoC stereo playback DAI using dmaengine PCM.

## Important APIs/Data Structures
`struct img_prl_out` stores MMIO base, `sys` and `ref` clocks, DMA data, device pointer, and reset control. The driver exposes `img_prl_out_dai` with stereo playback at 8 kHz to 192 kHz and S24_LE or S32_LE formats.

## Control Flow
Probe maps the resource, gets reset and clocks, enables the system clock, programs a default edge setting, resets the controller, enables runtime PM, fills DMA data, and registers the component and dmaengine PCM. `hw_params` validates stereo format, sets `ref` to `rate * 256`, and configures high packing for S32. Trigger start sets the module-enable bit; stop resets the controller.

## Dependencies
The driver depends on MMIO, exclusive reset, `sys` and `ref` clocks, runtime PM, dmaengine PCM, and compatible `img,parallel-out`.

## Integration Points
Machine drivers bind to the playback DAI. DMA writes to the TX FIFO with 32-bit width and maxburst 4. Runtime PM only gates the reference clock, while the system clock is enabled for the driver lifetime.

## Risks
The driver ignores `clk_set_rate()` failure in `hw_params`, so downstream clock refusal may lead to incorrect output frequency. Only two channels are accepted. Stop resets the block, so any state not restored by reset preservation can be lost.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_PARALLEL_OUT`. Runtime checks should verify stereo S24/S32 playback, reference-clock rate selection, trigger reset behavior, and runtime PM clock transitions.
