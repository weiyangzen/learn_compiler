# Research: sources/linux/sound/soc/img/img-i2s-out.c

## Purpose
This file implements the IMG I2S output controller as an ASoC playback DAI using dmaengine PCM. It configures reference clock selection, per-lane enablement, master/slave mode, clock polarity, and active channel count.

## Important APIs/Data Structures
`struct img_i2s_out` stores MMIO state, `sys` and `ref` clocks, DMA data, reset control, active/max lane counts, force-clock-active state, and suspend snapshots. Key callbacks are runtime PM, reset, trigger, `hw_params`, `set_fmt`, DAI probe, and DMA slave config preparation.

## Control Flow
Probe maps registers, reads `img,i2s-channels`, gets reset and clocks, initializes default global/channel registers, resets hardware, sets DMA data, and registers the component and dmaengine PCM. `set_fmt` programs continuous clock, provider mode, polarity, and I2S/left-justified channel timing. `hw_params` only accepts S32_LE, chooses a reference clock near `rate * 256` or `rate * 384`, programs the clock selector and active channel count, and enables the required lanes. Stop-like triggers reset the block.

## Dependencies
The driver depends on MMIO, exclusive reset, `sys` and `ref` clocks, runtime PM, dmaengine PCM, and DT compatible `img,i2s-out`.

## Integration Points
Machine drivers see a playback DAI with channels from 2 to `img,i2s-channels * 2`. DMA uses the TX FIFO address, 32-bit width, and burst scaling by active I2S lane count.

## Risks
Only S32_LE is accepted despite channel register format constants. Clock setting may be rejected by another clock consumer, so the driver re-reads the actual rate and selects the least-bad divider. Reset on stop preserves selected clock/data state only through explicit reconstruction.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_I2S_OUT`. Runtime tests should exercise slave and master format modes, continuous and gated clock behavior, suspend/resume restore, multi-lane playback, and rejection of non-S32 formats.
