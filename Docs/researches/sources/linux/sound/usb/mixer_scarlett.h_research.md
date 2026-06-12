# Research: sources/linux/sound/usb/mixer_scarlett.h

## Purpose

`mixer_scarlett.h` declares the first-generation Focusrite Scarlett and Focusrite Forte mixer creation hooks.

## Important APIs/Data Structures

- `int snd_scarlett_controls_create(struct usb_mixer_interface *mixer);` creates first-generation Scarlett mixer, routing, clock, and matrix controls.
- `int snd_forte_controls_create(struct usb_mixer_interface *mixer);` creates Focusrite Forte controls, including Forte-specific input controls.

## Control Flow

The header has no executable flow. It provides prototypes so the quirk dispatcher can call the correct implementation after matching a Focusrite USB ID.

## Dependencies

The prototypes depend on `struct usb_mixer_interface` being visible as a type in including files. Implementation dependencies are kept out of the header, which limits rebuild coupling to the quirk dispatcher and `mixer_scarlett.c`.

## Integration Points

`mixer_quirks.c` includes this header and dispatches Focusrite Forte and first-generation Scarlett USB IDs to these functions. Newer Scarlett generations use separate headers and implementation files, so this header is specifically the boundary for the older Scarlett/Forte path.

## Risks

Signature changes must be coordinated with `mixer_quirks.c` and `mixer_scarlett.c`. The include guard prevents duplicate declarations, but the header does not include a forward declaration itself, so unusual include orders would need another header to have introduced `struct usb_mixer_interface`.

## Test/Build Signals

Successful USB-audio build and link confirm both declarations match their implementations and dispatcher call sites. Runtime signals are the ALSA controls created by `mixer_scarlett.c` for supported Forte and first-generation Scarlett devices.
