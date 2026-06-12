# Research: sources/linux/sound/soc/img/img-spdif-out.c

## Purpose
This file implements an IMG SPDIF output controller as an ASoC stereo playback DAI using dmaengine PCM. It manages IEC958 channel status controls, reference clock selection, reset preservation, and runtime PM.

## Important APIs/Data Structures
`struct img_spdif_out` stores a spinlock, MMIO base, `sys` and `ref` clocks, DMA data, reset control, and suspend snapshots for control/status registers. `img_spdif_out_controls` exposes IEC958 playback mask and default status controls.

## Control Flow
Probe maps MMIO, gets reset and clocks, enables runtime PM, writes initial control flags, resets the block, initializes the spinlock, sets DMA data, and registers the component and dmaengine PCM. `hw_params` validates stereo S32_LE, chooses a reference clock close to `rate * 256` or `rate * 384`, then sets the clock selector bit. Trigger start sets the stream-run bit; stop resets the block while preserving status registers under lock.

## Dependencies
The driver depends on MMIO, exclusive reset, `sys` and `ref` clocks, runtime PM, dmaengine PCM, ASoC DAI controls, and compatible `img,spdif-out`.

## Integration Points
Machine drivers use the playback DAI. Userspace can read and set IEC958 channel status bytes through standard PCM controls. DMA writes to the TX FIFO with 32-bit width and maxburst 4.

## Risks
The driver calls `clk_set_rate()` without checking its return, then adapts selector state from the resulting rate; if the clock cannot move close enough, audio rate accuracy depends on the clock tree. Reset on stop must preserve channel status correctly. Only stereo S32_LE streams are supported.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_SPDIF_OUT`. Runtime tests should check IEC958 status get/set, 256x versus 384x reference selection, stop-trigger reset preservation, suspend/resume restore, and rejection of unsupported PCM formats.
