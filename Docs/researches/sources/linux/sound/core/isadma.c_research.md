# Research: sources/linux/sound/core/isadma.c

## Purpose
This file provides helper functions for legacy ISA DMA programming and managed ISA DMA reservation. It abstracts common DMA controller operations for older ALSA drivers.

## Important APIs/Data Structures
Public APIs are `snd_dma_program()`, `snd_dma_disable()`, `snd_dma_pointer()`, and `snd_devm_request_dma()`. `struct snd_dma_data` stores the DMA channel for devres cleanup.

## Control Flow
`snd_dma_program()` claims the ISA DMA lock, disables the channel, clears the flip-flop, sets mode/address/count, and enables the channel unless `DMA_MODE_NO_ENABLE` is set. `snd_dma_disable()` clears and disables a channel under the same lock. `snd_dma_pointer()` reads the DMA residue twice, handles buggy bridge behavior, and converts remaining byte count to a current buffer offset. The managed request helper reserves a channel and registers a devres callback that disables and frees it.

## Dependencies
It depends on Linux ISA DMA APIs, `isa_dma_bridge_buggy`, devres, and ALSA core export infrastructure.

## Integration Points
Legacy ISA sound drivers use these helpers for playback/capture buffer programming and pointer reporting. Managed drivers can tie DMA channel lifetime to their device object.

## Risks
ISA DMA counters can roll over while being read; the code chooses the higher residue to reduce error. Pointer reporting returns zero for residue zero or residue beyond size. Incorrect mode/address/count inputs can still program invalid hardware state.

## Test/Build Signals
Build requires ISA DMA support. Runtime signals are correct PCM position reporting on ISA devices, absence of debug pointer overflow errors, and automatic DMA release when a managed device unbinds.
