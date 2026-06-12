# Research: sources/linux/sound/soc/kirkwood/kirkwood-i2s.c

## Purpose

This file implements the Marvell Kirkwood/Dove/Armada audio CPU DAI driver for I2S and S/PDIF, including clock selection, PLL/DCO programming, stream format setup, and playback/capture trigger sequencing.

## Important APIs and Data Structures

- Two DAI arrays expose `i2s` and `spdif`, with either fixed DCO rates or continuous-rate external-clock variants.
- `kirkwood_i2s_dai_ops` provides startup, trigger, hw_params, and set_fmt callbacks.
- Armada 38x helpers map PLL and SoC-control registers and optionally select S/PDIF mode.
- `struct kirkwood_dma_data` holds shared controller state, clocks, register bases, cached playback/capture control values, IRQ, and burst size.

## Control Flow

Probe allocates state, maps registers, gets IRQ and clocks, applies Armada 38x quirks, chooses burst size, switches to external-clock DAI definitions if usable, enables clocks, registers the component and DAIs, then initializes hardware into an interrupt-disabled and stream-disabled state. Runtime `set_fmt` programs I2S justification. `hw_params` selects DCO/PLL or external clock, sets sample size, channel mode, and enable masks. Trigger handlers perform hardware-specific playback busy waits, program mute/pause/enable bits, and enable or disable byte-count interrupts.

## Dependencies

The driver depends on OF compatibles `marvell,kirkwood-audio`, `marvell,dove-audio`, `marvell,armada370-audio`, `marvell,armada-380-audio`, optional platform data, clocks, MMIO resources, and the `kirkwood_soc_component` PCM component.

## Integration Points

It registers the CPU DAIs and component used by board drivers such as Armada 370 DB. It shares DMA data and register state with `kirkwood-dma.c`.

## Risks

Clock programming differs between internal DCO, Armada 38x PLL, and external clock paths. Trigger order and mute bits are hardware-sensitive, and playback waits for busy deassertion to avoid underruns. Armada 38x mode selection depends on DT `spdif-mode`.

## Test and Build Signals

Build of `snd-soc-kirkwood` should compile this file with `kirkwood-dma.c`. Runtime signals include mode log messages, external clock detection, DCO/PLL lock, registered `i2s` and `spdif` DAIs, and clean playback/capture start/stop without byte interrupt warnings.
