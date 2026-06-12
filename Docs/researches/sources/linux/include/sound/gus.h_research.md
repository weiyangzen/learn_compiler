# Research: sources/linux/include/sound/gus.h

## Purpose
This header defines the shared ALSA Gravis UltraSound/GF1 driver interface. It contains I/O port offsets, GF1 global and voice register definitions, memory manager structures, DMA blocks, voice and card state, inline I/O helpers, and exported functions for GF1/GUS memory, DMA, voices, PCM, MIDI, timers, interrupts, and suspend/resume.

## Important APIs/Data Structures
Macro groups include `GUSP()`, GUS I/O ports, GF1 global and voice registers, ICS mixer device IDs, DMA command flags, volume ranges, memory owner/block flags, interrupt handler flags, and voice type/flag constants. Structures include `snd_gf1_bank_info`, `snd_gf1_mem_block`, `snd_gf1_mem`, `snd_gf1_dma_block`, `snd_gus_port`, `snd_gus_voice`, `snd_gf1`, and top-level `snd_gus_card`. Inline helpers select active voice and access the MIDI UART. Exported APIs cover GF1 register/DRAM I/O, memory allocation/free, DMA transfer, volume/frequency translation, voice allocation/control, mixer/PCM/card creation, IRQ, raw MIDI, DRAM user I/O, and timers.

## Control Flow
Driver flow is: create and initialize a `snd_gus_card`, set up GF1 ports/resources/IRQ/DMA/memory, initialize memory and DMA queues, register PCM/mixer/MIDI/timers, allocate voices for PCM/synth/MIDI, program GF1 registers, and dispatch interrupts to MIDI/timer/DMA/voice handlers. Suspend/resume paths save or reinitialize GF1, UART, timers, and DMA state.

## Dependencies
The header includes ALSA PCM, rawmidi, timer, sequencer MIDI emulation, seq-device, and Linux I/O headers. It depends on kernel locks/resources, user-copy annotations, ISA-style I/O, and ALSA card/PCM/MIDI/sequencer infrastructure.

## Integration Points
GUS-family card drivers share this state and function set across reset, PCM, synthesizer, MIDI UART, mixer, memory manager, DMA, timer, interrupt, proc, and DRAM access implementation files.

## Risks
GF1 active voice selection and register access are stateful and must be locked correctly. Onboard DRAM allocation, 8/16-bit bank alignment, DMA direction/width flags, and shared IRQ/DMA handling are common failure points. User-accessible DRAM read/write paths must enforce bounds and ROM restrictions.

## Test/Build Signals
Build signal is successful GUS driver compilation. Runtime signals include card creation, GF1 memory detection/allocation, stable voice allocation/free, PCM playback/capture, MIDI UART I/O, timer events, DMA completion callbacks, interrupt profiling without lost voices, DRAM read/write correctness, and suspend/resume recovery.
