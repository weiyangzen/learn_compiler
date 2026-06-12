# Research: sources/linux/sound/pci/echoaudio/echoaudio.h

## Purpose
This header defines the shared Echoaudio driver model: card IDs, clock and digital mode constants, gain limits, pipe states, core per-pipe/per-card structures, helper prototypes, register accessors, and pipe/bus indexing helpers.

## Important APIs and Data Structures
Important constants include PCI IDs, subsystem IDs, max channel counts, clock IDs and bitmasks, digital mode IDs and capability masks, gain limits, and pipe states. `struct audiopipe` tracks DMA counter, period state, position, index, interleave, SG page, PCM hardware, constraints, and state. `struct audioformat` describes interleave, sample width, mono expansion, and endianness. `struct echoaudio` is the central device state with locks, substreams, card/PCI/MMIO state, comm page, pipe masks, sample rate, digital/clock modes, gains, firmware cache, optional MIDI state, and optional 3G dynamic layout.

## Control Flow
The header provides inline helpers for clearing DSP handshake, reading/writing DSP registers, and converting wrapper-defined pipe/bus macros into functions. These helpers feed generic PCM/control code and allow 3G cards to use dynamic indexes while other cards use constants.

## Dependencies
It includes `echoaudio_dsp.h` and expects card wrapper files to define feature macros and `PX_*`/`BX_*` macros before generic code is compiled.

## Integration Points
All listed Echoaudio card wrappers include this header. `echoaudio.c`, `darla20_dsp.c`, `darla24_dsp.c`, `echo3g_dsp.c`, and `echoaudio_3g.c` use these types and helpers.

## Risks
The header is sensitive to compile-time feature macros and pipe/bus macro definitions. Large fixed-size arrays assume max channel constants are sufficient for all card variants. Typo-prone hardware state fields in `struct echoaudio` are shared across many included source files.

## Test and Build Signals
Build success across card variants validates macro compatibility and type layout. Runtime signals include correct channel counts from inline helpers, stable DSP register access, and coherent card state across PCM/control/IRQ paths.
