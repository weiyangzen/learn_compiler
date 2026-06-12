# Research: sources/linux/sound/soc/renesas/fsi.c

## Purpose

`fsi.c` implements the Renesas/SuperH Fifo-attached Serial Interface ASoC driver. It supports FSI1/FSI2 ports A and B, I2S/left-justified/SPDIF formats, PIO or DMA playback, PIO capture, clock programming, interrupt-driven FIFO service, runtime PM, and OF/platform-data configuration.

## Important APIs/Data Structures

- `struct fsi_stream` tracks one playback/capture stream, buffer/sample positions, FIFO capacity, sample width, error counters, DMA channel, and handler.
- `struct fsi_priv` represents one FSI port and stores base/physical address, stream objects, clock state, format flags, and port capabilities.
- `struct fsi_master` owns shared MMIO, port A/B state, core version, and spinlock.
- `struct fsi_stream_handler` abstracts PIO and DMA operations.
- `fsi_soc_dai[]` registers `fsia-dai` and `fsib-dai`.

## Control Flow

Probe identifies FSI1/FSI2 from OF or platform ID, maps registers, initializes FSIA/FSIB port flags and handlers, probes DMA or falls back to PIO, enables runtime PM, requests IRQ, and registers the ASoC component and DAIs. DAI startup invalidates clock rate. `set_fmt` configures master/slave, inversion, clock source, and audio format. `hw_params` records sample rate for master clock generation. Trigger start initializes stream state, programs clocks/FIFO/format, starts the handler, and performs an initial transfer. Interrupts service active port streams and clear FIFO error/status bits. Stop shuts down clocks, stops handlers, and clears stream state.

## Dependencies

The driver depends on ASoC DAI/component APIs, raw MMIO, clock framework, DMAEngine or SuperH SH-DMA filters, OF properties, `sound/sh_fsi.h` platform data, and suspend/resume PM hooks.

## Integration Points

It is selected by `SND_SOC_SH4_FSI` and can be used by simple-card or board drivers as a CPU DAI. OF properties such as `fsia,spdif-connection`, `fsia,stream-mode-support`, and `fsia,use-internal-clock` configure port behavior.

## Risks

The driver has complex sample/frame/buffer accounting and mixed interrupt/DMA paths. Clock generation searches for the best divider combination and can reject unsupported rates. Capture DMA is not implemented symmetrically with playback. A duplicated `clk_cpg` bitfield declaration suggests maintenance risk.

## Test/Build Signals

Signals include successful probe for `renesas,sh_fsi` or `renesas,sh_fsi2`, DMA-to-PIO fallback messages when DMA is absent, valid 8-96 kHz S16/S24 playback/capture constraints, period elapsed callbacks, and no overrun/underrun errors on stream quit.
