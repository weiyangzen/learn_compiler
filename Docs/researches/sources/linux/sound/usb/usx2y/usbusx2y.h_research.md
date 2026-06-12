# Research: sources/linux/sound/usb/usx2y/usbusx2y.h

## Purpose
This header defines the private structures and constants for the legacy US-X2Y ALSA USB driver. It describes URB counts, variable packet configuration, async pipe-4 sequences, device state, substream state, and shared helper declarations.

## Important APIs/Data Structures
`struct usx2ydev` owns USB device state, interrupt/async pipe-4 URBs, sample rate/format, chip status, PCM mutex, shared control memory, hwdep PCM memory, substream array, wait queues, MIDI list, and PCM count. `struct snd_usx2y_substream` tracks endpoint, max packet size, atomic state, hardware pointers, transfer counters, URBs, and playback temp buffer.

## Control Flow
The header has no executable flow but defines the state machine values used by PCM code: STOPPED, STARTING stages, PREPARED, PRERUNNING, and RUNNING. Audio prepare/start/completion paths transition these states while synchronizing capture and playback URBs.

## Dependencies
It includes shared USB audio and MIDI headers, US-428 control definitions, and `usx2yhwdeppcm.h`. It also references ALSA PCM, USB URB, waitqueue, mutex, and list primitives through included kernel headers.

## Integration Points
All legacy US-X2Y implementation files include this header. The `usx2y(card)` macro defines the ALSA card private-data convention. Declarations connect USB probe, pipe-4 setup, audio creation, and hwdep PCM creation.

## Risks
The substream state machine is integer/atomic based and spread across several files, making invalid transitions hard to audit. The header exposes all internals to every translation unit. Variable `nrpacks` changes URB allocation and timing assumptions globally.

## Test/Build Signals
Compile-time checks include structure visibility for all legacy files and valid flexible-array allocation use. Runtime signals include stable state transitions through prepare/start/stop, synchronized duplex operation, and correct behavior with different `nrpacks` settings.
