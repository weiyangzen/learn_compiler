# Research: sources/linux/drivers/usb/gadget/legacy/gmidi.c

## Purpose
This file implements the legacy `g_midi` USB MIDI gadget. It creates a single MIDI function configuration backed by the USB MIDI function implementation and exposes module parameters for ALSA identity, buffering, and port counts.

## Important APIs and Data Structures
Important state includes `device_desc`, `midi_config`, string tables, `fi_midi`, `f_midi`, and module parameters `index`, `id`, `buflen`, `qlen`, `in_ports`, and `out_ports`. Main callbacks are `midi_bind()`, `midi_bind_config()`, and `midi_unbind()`.

## Control Flow
Bind obtains the `midi` function instance, copies module parameters into `struct f_midi_opts`, assigns string IDs, sets the configuration string, and registers one configuration. The configuration callback obtains the concrete MIDI function and adds it. Unbind releases the function and its instance.

## Dependencies
The file depends on libcomposite, USB gadget APIs, ALSA init defaults, `u_midi.h`, USB string helpers, and composite option overwrite support.

## Integration Points
`USB_MIDI_GADGET` builds this as `g_midi` and selects `USB_F_MIDI` plus ALSA raw MIDI support. The function registry supplies the MIDI function, which exposes ALSA MIDI ports and USB MIDI endpoints.

## Risks
Module parameters are copied only during bind, so runtime changes do not affect an already bound gadget. Port counts, queue length, and buffer length must be acceptable to the MIDI function implementation. There is minimal error recovery because the driver has only one function instance and one configuration.

## Test and Build Signals
Build requires sound and raw MIDI support. Runtime signals include host MIDI device enumeration, ALSA card creation with configured index/id, working IN/OUT MIDI ports, and clean module unload.
