# Research: sources/linux/sound/soc/loongson/loongson1_ac97.c

## Purpose

This file implements the Loongson-1 AC97 controller driver, including AC97 bus operations, DAI setup, DMA metadata, register configuration, and sleep/resume handling.

## Important APIs and Data Structures

- `struct ls1x_ac97` stores MMIO base, regmap, mapped DMA base addresses, and playback/capture DMA data.
- `ls1x_ac97_ops` implements AC97 reset, read, write, and init callbacks.
- `ls1x_ac97_dai[]` exposes one playback/capture DAI with 8-bit and 16-bit signed/unsigned formats.
- `ls1x_ac97_component` is the ASoC component driver.

## Control Flow

Probe maps controller registers, initializes regmap, maps named `audio-tx` and `audio-rx` resources for DMA, registers generic dmaengine PCM, registers the component/DAI, and installs AC97 bus ops. AC97 read/write commands poll interrupt raw bits and clear completion registers. Init configures output/input FIFOs, DMA enable bits, channels, and variable-rate flags. `hw_params` adjusts stereo and sample width bits. Suspend disables DMA/channel bits and requests resume state; resume re-enables them and waits for resume completion.

## Dependencies

The driver depends on OF compatible `loongson,ls1b-ac97`, named memory resources, MMIO regmap, AC97 core, ASoC, dmaengine PCM, and Loongson1 APB DMA infrastructure.

## Integration Points

It provides the CPU DAI and AC97 bus operations needed by AC97 codec drivers and generic dmaengine PCM.

## Risks

The file uses a global `ls1x_ac97` pointer for AC97 bus callbacks, so multiple controllers would conflict. DMA address bit packing relies on hardware-specific descriptor/control fields. Poll timeouts indicate codec bus or power-state problems.

## Test and Build Signals

Build with `CONFIG_SND_LOONGSON1_AC97` should compile the driver. Runtime signals include successful AC97 codec register access, no read/write timeout logs, registered PCM devices, and suspend/resume polling completion.
