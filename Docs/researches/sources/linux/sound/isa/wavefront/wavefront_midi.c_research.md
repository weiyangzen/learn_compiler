# Research: sources/linux/sound/isa/wavefront/wavefront_midi.c

## Purpose
This file implements the low-level raw MIDI interface for the WaveFront ICS2115, including virtual MIDI mode that exposes separate internal synth and external MIDI buses through one UART-like hardware interface.

## Important APIs/data structures
- Exported rawmidi ops are `snd_wavefront_midi_output` and `snd_wavefront_midi_input`.
- Public routines include `snd_wavefront_midi_start()`, `snd_wavefront_midi_interrupt()`, `snd_wavefront_midi_enable_virtual()`, and `snd_wavefront_midi_disable_virtual()`.
- `snd_wavefront_midi_t` stores MPU port addresses, mode flags, substreams, virtual-routing state, timer state, and locks.
- Switch bytes `WF_INTERNAL_SWITCH` and `WF_EXTERNAL_SWITCH` route data between virtual buses.

## Control flow
Open/close marks the selected internal or external MPU side active based on the rawmidi private ID. Output trigger starts a timer and calls the writer. The writer first drains the current output side, then switches to the other side if needed by emitting a virtual switch byte, filtering switch bytes from user data when virtual mode is active. The interrupt handler reads incoming bytes, updates the current source on switch bytes, delivers data to the triggered input substream, and then tries to push pending output. MIDI start waits for output readiness, enables UART mode, waits for ACK, routes external MIDI to synth, resets virtual MIDI mode off, enables the software virtual state, and requests hardware virtual mode on.

## Dependencies
The file depends on WaveFront command helpers and constants from `sound/snd_wavefront.h`, rawmidi APIs, Linux timers, port I/O, locks initialized by `wavefront.c`, and the shared ICS2115 IRQ path in `wavefront.c`.

## Integration points
`wavefront.c` calls `snd_wavefront_midi_start()` before creating internal and external rawmidi devices, then assigns these ops to each device. The ICS2115 IRQ handler calls `snd_wavefront_midi_interrupt()` after `interrupts_are_midi` is set. The synth command channel is used to enable MIDI routing and virtual MIDI mode.

## Risks
Several comments flag hard timing loops as needing fixes. The interrupt handler uses static `substream` and `mpu` state, so behavior assumes serialized handling for the device. Virtual mode deliberately consumes reserved switch bytes from user output. Timer reference counting through `istimer` must stay balanced across triggers and empty-output transitions.

## Test/build signals
Runtime signals include two duplex rawmidi devices for internal and external WaveFront MIDI, successful UART ACK on start, virtual MIDI enable warnings only when hardware refuses the mode, input routing based on switch bytes, and output progress from both interrupt and timer paths. Build signal is inclusion in the `snd-wavefront` module.
