# Research: sources/linux/sound/isa/wavefront/wavefront.c

## Purpose
This file is the card-level ALSA driver for Turtle Beach WaveFront cards such as Maui, Tropez, and Tropez+. It handles module parameters, ISA/PnP resource discovery, CS4232 WSS PCM setup, OPL3 setup, ICS2115 wavetable setup, optional CS4232 MPU-401, WaveFront internal/external MIDI devices, optional YSS225 FX hwdep, and module registration.

## Important APIs/data structures
- `snd_wavefront_card_t` is allocated as card private data and contains `wavefront` synth/MIDI/IRQ state plus PnP handles.
- `snd_wavefront_pnp()` extracts PnP logical-device resources for WSS, optional CS4232 MIDI, and ICS2115.
- `snd_wavefront_probe()` is the central setup function for both ISA and PnP paths.
- `snd_wavefront_ics2115_interrupt()` switches between synth-internal interrupt handling and MIDI interrupt handling based on `interrupts_are_midi`.

## Control flow
The probe path creates the WSS codec, PCM, timer, optional OPL3, reserves the ICS2115 I/O region, registers its IRQ, detects and starts the WaveFront synth, creates the synth hwdep, builds the WSS mixer, optionally creates the CS4232 MPU-401, creates internal and external ICS2115 rawmidi devices through a shared initialization gate, optionally creates the FX hwdep for Tropez+, fills card names, and registers the card. ISA probing requires explicit CS4232 and ICS2115 ports. PnP probing activates logical devices and then reuses the same common probe.

## Dependencies
The file depends on ALSA WSS, OPL3, MPU-401 UART, rawmidi/hwdep APIs, ISA and PnP infrastructure, and WaveFront-specific routines from `snd_wavefront.h`, `wavefront_fx.c`, `wavefront_midi.c`, and `wavefront_synth.c`.

## Integration points
This file is the module owner for the `snd-wavefront` build. It invokes FX initialization from `wavefront_fx.c`, rawmidi ops from `wavefront_midi.c`, and synth detect/start/ioctl hooks from the synth implementation. PnP IDs cover Tropez and Tropez+ cards and map logical devices to ALSA subdevices.

## Risks
The optional CS4232 MPU consumes an extra IRQ and is disabled unless explicitly requested. A static `first` flag in MIDI creation starts the shared ICS2115 MIDI interface only once, so assumptions about one card/init ordering matter. There are FIXME comments for suspend/resume. The interrupt path changes ownership from synth to MIDI after MIDI start, so initialization order is important.

## Test/build signals
Runtime signals include WSS PCM/timer/mixer, optional OPL3 hwdep, `ICS2115 Wavetable MIDI Synthesizer` hwdep, internal and external `WaveFront MIDI` rawmidi devices, optional `YSS225` FX hwdep, and card driver name `Tropez+` when FX is detected. Build signal is inclusion in `snd-wavefront-y`.
