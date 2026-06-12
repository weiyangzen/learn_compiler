# Research: sources/linux/sound/soc/au1x/psc-ac97.c

## Purpose
This file implements the PSC AC97 CPU DAI for Au12x0/Au1550-style Alchemy SoCs. It configures PSC AC97 mode, exposes AC97 bus operations, manages stream start/stop, and hands PSC DBDMA IDs to the PCM platform.

## Important APIs and Data Structures
- `struct au1xpsc_audio_data` stores PSC MMIO, cached AC97 config, current rate, DAI driver copy, PM registers, mutex, and DMA IDs.
- `psc_ac97_ops` provides AC97 codec read, write, cold reset, and warm reset callbacks.
- `au1xpsc_ac97_dai_template` describes stereo playback/capture at 8-48 kHz with S16_LE and S20_3BE formats.
- `au1xpsc_ac97_workdata` is a singleton used by AC97 bus callbacks.

## Control Flow
Probe allocates context, maps MMIO, obtains playback/capture DBDMA resources, builds default FIFO/decode config, preserves PSC clock selection, switches the PSC into AC97 mode, copies the DAI template with an instance-specific name, registers AC97 bus ops, registers the component/DAI, and publishes the singleton. AC97 read/write callbacks issue commands and wait for command-done events with retries. `hw_params()` validates active-stream compatibility or disables/reconfigures/enables the AC97 controller with selected bit depth and front L/R slots. Trigger clears FIFOs and starts or stops TX/RX, waiting for busy bits to clear on stop.

## Dependencies
The driver depends on Au1xxx PSC register definitions, raw MMIO access, ASoC AC97 infrastructure, platform DMA resources, PM helpers, and the `au1xpsc-pcm` DBDMA platform component.

## Integration Points
The platform driver name is `au1xpsc_ac97`. Board drivers bind to instance-specific DAI names copied from `dev_name(&pdev->dev)`, such as `au1xpsc_ac97.1`, and to matching `au1xpsc-pcm` platform instances.

## Risks
The AC97 bus callback path is singleton-based, so multiple PSC AC97 instances are not truly supported. Hardware readiness is polled with busy waits and timeouts. Active duplex streams must keep matching bit depth/rate. PM resume restores only PSC selection; later AC97 reset is expected to rebuild configuration.

## Test and Build Signals
Build with `SND_SOC_AU1XPSC_AC97` and AC97 codec support. Runtime validation should cover codec reset/read/write, DB1200/DB1300/DB1550 AC97 card binding, stream parameter negotiation, trigger start/stop, DBDMA playback/capture, and suspend/resume followed by codec reinitialization.
