# Research: sources/linux/include/sound/snd_wavefront.h

## Purpose
This header defines the ALSA driver-internal model for Turtle Beach WaveFront synthesizer cards, including the synth core, MIDI interface, hardware-dependent control entry points, and optional FX processor support.

## Important APIs and Data Structures
Typedefs expose `snd_wavefront_midi_t`, `snd_wavefront_card_t`, and `snd_wavefront_t`. `struct _snd_wavefront_midi` stores MPU I/O base, virtual/timer state, selected input/output MPU, mode, rawmidi substreams, timer, and spinlocks. `struct _snd_wavefront` stores IRQ/base resources, port offset macros, FX port macros, firmware/hardware status, patch/program/sample state arrays, interrupt synchronization, MIDI substructure, and ALSA card pointer. `struct _snd_wavefront_card` embeds the core and optional PnP devices. Declared APIs cover MIDI ops, virtual MIDI enable/disable, interrupts, start/detect, command transport, synth hwdep ioctl/open/release, and FX start/detect/ioctl/open/release.

## Control Flow
Card detection initializes hardware resources and identifies WaveFront capabilities. Start routines bring up the synthesizer, MIDI interface, and optional FX processor. Interrupt handlers update IRQ state and dispatch MIDI/internal events. Hardware-dependent file operations expose synth and FX controls to user space through ALSA hwdep callbacks.

## Dependencies
The header depends on ALSA MPU401, hwdep, rawmidi, and WaveFront UAPI definitions; timers, wait queues, spinlocks, resources, and optional PnP devices are referenced through included or surrounding kernel headers.

## Integration Points
It connects the low-level WaveFront ISA/PnP hardware driver with ALSA rawmidi and hwdep subsystems. The MIDI rawmidi operation tables are exposed here so rawmidi device setup can bind to WaveFront-specific input/output behavior.

## Risks
The port macros are relative to the `base` field and rely on correct I/O resource allocation. Interrupt fields are volatile state shared with handlers and waiters, so locking and wakeups must be correct. Patch, program, and sample arrays depend on UAPI maximum constants and must not be indexed beyond their hardware-defined sizes.

## Test and Build Signals
Build signals include WaveFront driver compilation with rawmidi, hwdep, MPU401, and optional PnP support. Runtime signals include hardware detection, MIDI input/output, command acknowledgements, interrupt wakeups, synth hwdep ioctl behavior, FX detection on Tropez-style cards, and clean release of I/O resources.
