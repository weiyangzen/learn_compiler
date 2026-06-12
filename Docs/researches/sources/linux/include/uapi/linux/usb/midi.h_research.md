# Research: sources/linux/include/uapi/linux/usb/midi.h

## Purpose
This header exports USB MIDI streaming descriptor constants and layouts.

## Important APIs/Data Structures
Constants define MIDI streaming descriptor subtypes, endpoint subtypes, and embedded/external jack types. Structures include `usb_ms_header_descriptor`, `usb_midi_in_jack_descriptor`, `usb_midi_source_pin`, `usb_midi_out_jack_descriptor`, and `usb_ms_endpoint_descriptor`. Declaration macros build variable-length output-jack and endpoint descriptor structs.

## Control Flow
USB MIDI host or gadget code parses or emits class-specific descriptors describing MIDI jacks, source pins, and endpoint associations.

## Dependencies
It depends on USB descriptor conventions and Linux fixed-width types from the include environment.

## Integration Points
It integrates USB MIDI class drivers, ALSA raw MIDI support, and USB gadget MIDI descriptor generation.

## Risks
Output jack and endpoint descriptors are variable length; pin counts must match the generated structure size and descriptor length fields.

## Test/Build Signals
Build signals include descriptor generator/parser compilation. Runtime signals include correct USB MIDI enumeration and endpoint-to-jack routing.
