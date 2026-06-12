# Research: sources/linux/sound/pci/pcxhr/pcxhr.h

## Purpose

This header defines the shared state model and exported high-level interfaces for the Digigram PCXHR driver. It is the central contract between PCI/PCM lifecycle code, firmware loading, mixer controls, low-level DSP transport, and HR222-specific helpers.

## Important APIs/Data Structures

- Version macros expose driver version `0.9.6`.
- Constants define maximum logical cards, playback streams per chip, and DSP/PCM granularity values.
- `enum pcxhr_clock_type` enumerates internal, word-clock, AES sync, and AES input clock sources, with HR22 aliases for stereo cards.
- `struct pcxhr_mgr` stores shared PCI resources, per-card pointers, IO ports, locks, DSP/firmware state, board capability flags, hostport DMA buffer, clock/rate state, interrupt counters, async error counters, and cached HR222 Xilinx/DSP register values.
- `struct pcxhr_stream` tracks one ALSA substream, format, pipe, status, timer-derived PCM pointer state, and channel count.
- `struct pcxhr_pipe` records whether a DSP pipe is defined, capture/playback direction, and first audio index.
- `struct snd_pcxhr` is the per-ALSA-card object with card/PCM pointers, playback and capture pipes/streams, stream counts, mixer state, microphone state, phantom power, and IEC958 bits.
- Exported prototypes are `pcxhr_create_pcm()`, `pcxhr_set_clock()`, and `pcxhr_get_external_clock()`.

## Control Flow

The header itself has no executable control flow, but it defines the state transitions used elsewhere: streams move from free/open/scheduled/started/running/stop/paused, pipes move from undefined to defined, and the manager carries shared clock/timer state across every logical card attached to a PCI board.

## Dependencies

It includes Linux interrupt and mutex headers plus ALSA PCM definitions. It forward-declares `struct snd_pcxhr`, `struct pcxhr_mgr`, `struct pcxhr_stream`, and `struct pcxhr_pipe` for cross-file type sharing.

## Integration Points

Every listed PCXHR C file includes or depends on this header directly or indirectly. The manager structure is initialized in `pcxhr.c`, populated during firmware setup in `pcxhr_hwdep.c`, consumed by RMH transport in `pcxhr_core.c`, and used by both generic and HR222 mixer/control paths.

## Risks

Because this header stores many cross-module invariants, field changes can silently break assumptions in unrelated files. Bitfield capability flags affect control visibility and hardware programming. Timer fields in `pcxhr_stream` are updated under interrupt locking, so type changes or locking changes can affect PCM pointer correctness.

## Test/Build Signals

A clean build of all PCXHR objects verifies that declarations match definitions. Runtime validation comes from correct board capability detection, expected PCM stream counts, stable mixer controls, clock selection, and PCM pointer advancement under IRQ load.
