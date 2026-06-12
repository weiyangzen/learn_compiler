# Research: sources/linux/sound/soc/img/img-i2s-in.c

## Purpose
This file implements the IMG I2S input controller as an ASoC capture DAI backed by dmaengine PCM. It supports multiple stereo I2S lanes and configures channel packing, bit-clock filtering, and active channel count.

## Important APIs/Data Structures
`struct img_i2s_in` stores MMIO bases, sys clock, DMA data, max channel count, active channel count, suspend register snapshots, and a dynamically filled `snd_soc_dai_driver`. Key callbacks are runtime PM suspend/resume, `img_i2s_in_hw_params()`, `img_i2s_in_set_fmt()`, trigger, DAI probe, and DMA slave config preparation.

## Control Flow
Probe maps registers, reads `img,i2s-channels`, computes per-channel register base, gets the `sys` clock, enables runtime PM, initializes/reset-disables the hardware, sets default channel control registers, registers the component, and registers dmaengine PCM. `hw_params` validates even channel counts and formats, computes frame size and bit-clock filter settings, programs global and channel controls, flushes FIFOs, and enables active lanes. Trigger toggles the main enable bit.

## Dependencies
The driver depends on MMIO resources, `sys` clock, optional exclusive reset, runtime PM, dmaengine PCM, and DT compatible `img,i2s-in`.

## Integration Points
Machine drivers consume a capture DAI whose maximum channels are `img,i2s-channels * 2`. DMA integration uses source address `RX_FIFO`, width 4, and burst size scaled as `4 * i2s_channels`.

## Risks
The system clock must be at least six times bit-clock, with filter behavior changing at seven and eight times thresholds. Channel counts must be even and at least stereo. The no-reset fallback manually disables channels, so hardware state may depend on bootloader defaults.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_I2S_IN`. Runtime tests should check probe with and without reset, suspend/resume register restore, accepted S16/S24/S32 capture formats, DMA burst sizing, and rejection of odd or excessive channel counts.
