# Research: sources/linux/sound/firewire/digi00x/digi00x.h

## Purpose

Defines the Digi00x driver's shared data model, device register map, enums, constants, and cross-file function contracts.

## Important APIs and Data Structures

`struct snd_dg00x` is the central object containing the ALSA card, FireWire unit, mutex/spinlock, tx/rx AMDTP streams, tx/rx ISO resources, hwdep lock state, async address handler, console flag, and AMDTP domain. The header also defines `DG00X_ADDR_BASE`, register offsets, rate/clock/optical enums, MIDI port counts, and all subsystem prototypes.

## Control Flow

The header has no runtime control flow, but it establishes how probe-time setup, stream handling, PCM/MIDI devices, proc diagnostics, hwdep, and async transactions share state.

## Dependencies

Depends on Linux device/FireWire/module headers, ALSA core/PCM/hwdep/rawmidi/info headers, and shared FireWire helper headers `lib.h`, `iso-resources.h`, and `amdtp-stream.h`.

## Integration Points

Every Digi00x source file includes this header, so it is the integration contract for register addresses, lock ownership, stream resources, and user-visible event state.

## Risks

Changing struct layout or enum/register values can break several files at once. The register map includes unknown fields, so accidental writes to undocumented offsets are a firmware risk. `DOT_MIDI_*` constants must stay aligned with the protocol implementation.

## Test and Build Signals

Build signals are all Digi00x objects compiling against the declarations. Behavioral signals are consistent rate/channel tables, lock notifications, and successful registration of PCM, MIDI, hwdep, proc, and transaction components.
