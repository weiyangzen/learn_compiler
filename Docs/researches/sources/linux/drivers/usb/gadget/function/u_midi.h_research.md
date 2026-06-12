# Research: sources/linux/drivers/usb/gadget/function/u_midi.h

## Purpose
This header defines option state for the USB MIDI 1.0 gadget function.

## Important APIs and Data Structures
`struct f_midi_opts` embeds a USB function instance and stores ALSA card index, card ID, interface string, number of input and output virtual MIDI ports, request buffer length, queue length, a mutex, and reference count.

## Control Flow
The MIDI function allocates this option object, configfs populates the string and port/count parameters, and bind uses those fields to create USB MIDI descriptors plus ALSA rawmidi endpoints.

## Dependencies
The header depends on USB composite declarations. The actual MIDI data path and ALSA rawmidi integration live in the MIDI function implementation.

## Integration Points
`f_midi.c` uses this struct as the persistent configfs/function-instance state. The `buflen` and `qlen` values feed USB request allocation, while `in_ports` and `out_ports` shape endpoint jack/cable descriptors and ALSA-visible ports.

## Risks
Port counts and queue sizing must stay within what descriptors and endpoint bandwidth can support. Mutable strings are pointers, so allocation and freeing are owned by the implementation. Configfs writes must be serialized and blocked when `refcnt` indicates active use.

## Test and Build Signals
Build coverage is the MIDI gadget function. Runtime signals include configfs instance creation, ALSA rawmidi device visibility with requested port counts, USB host MIDI enumeration, traffic across IN/OUT ports, and safe unbind after active clients close.
