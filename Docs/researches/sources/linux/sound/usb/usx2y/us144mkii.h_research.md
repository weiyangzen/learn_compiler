# Research: sources/linux/sound/usb/usx2y/us144mkii.h

## Purpose
This header defines the private contract for the TASCAM US-144/US-144MKII driver. It centralizes USB IDs, endpoint numbers, vendor/UAC control values, buffer and URB sizing constants, PCM audio format constants, capture decode constants, the main `struct tascam_card`, and cross-file function declarations.

## Important APIs/Data Structures
`struct tascam_card` owns USB device/interface pointers, ALSA card/PCM/rawmidi handles, substream pointers, playback/feedback/capture/MIDI URBs, USB anchors, spinlocks, atomics, ring-buffer pointers, work items, MIDI FIFO state, routing selections, current sample rate, and feedback synchronization state. `struct us144mkii_frame_pattern_observer` stores precomputed feedback packet-size patterns.

## Control Flow
The header itself has no runtime flow, but it defines the state transitions used by implementation files: probe allocates and initializes `tascam_card`; PCM open/prepare/trigger update stream fields; URB completions consume feedback/capture/MIDI state; controls update routing fields under `lock`; suspend/disconnect kill anchors and free buffers.

## Dependencies
It includes Linux USB, workqueue, timer, kfifo, and ALSA core/control/PCM/rawmidi headers. It includes `us144mkii_pcm.h` near the end, making the PCM API part of this private umbrella header.

## Integration Points
Every US-144MKII implementation file includes this header. The declarations tie together main USB lifecycle code, PCM setup, playback/capture completion handlers, routing helpers, MIDI rawmidi support, and mixer control creation.

## Risks
Because the header exposes most driver internals, cross-file code can mutate shared state directly, increasing locking discipline requirements. The late inclusion of `us144mkii_pcm.h` creates a circular-looking dependency that is guarded but unusual. Constants encode reverse-engineered USB protocol details and have limited self-validation.

## Test/Build Signals
Compile-time signals include successful inclusion from all US-144MKII translation units and no incomplete type or declaration mismatches. Runtime signals are indirect: stable PCM, MIDI, controls, suspend/resume, and routing behavior all validate that the shared layout and constants match the device and callbacks.
