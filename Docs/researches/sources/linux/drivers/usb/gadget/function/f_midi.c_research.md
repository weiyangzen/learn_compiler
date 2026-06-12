# Research: sources/linux/drivers/usb/gadget/function/f_midi.c

## Purpose

`f_midi.c` implements a USB MIDI 1.0 gadget function. It exposes a configurable AudioControl plus MIDIStreaming USB function and bridges host USB-MIDI event packets to ALSA rawmidi substreams. It supports multiple virtual MIDI cables up to the 16-cable limit imposed by the USB-MIDI cable-number field.

## Important APIs/Data Structures

- `struct f_midi` is the function instance: `usb_function`, gadget/endpoints, ALSA card and rawmidi device, MIDIStreaming interface id, input/output substream arrays, queued IN request FIFO, work item, port counts, buffer sizing, and a flexible array of `struct gmidi_in_port`.
- `struct gmidi_in_port` tracks one gadget-to-host path: rawmidi output substream, active state, cable number, MIDI parser state, and temporary data bytes.
- MIDI parser states include `STATE_INITIAL`, parameter states, SysEx states, real-time handling, and finish states.
- USB descriptors include one AudioControl interface, one MIDIStreaming interface, bulk IN/OUT endpoint descriptors, class-specific MIDI jack descriptors assembled dynamically, and FS/HS/SS descriptor copies.
- ALSA rawmidi operations are `gmidi_in_ops` and `gmidi_out_ops`, mapping rawmidi output to USB IN and rawmidi input to USB OUT from the gadget perspective.
- Configfs options are generated for `index`, `buflen`, `qlen`, `in_ports`, `out_ports`, `id`, and `interface_string`.

## Control Flow

Allocation in `f_midi_alloc_inst` creates configfs defaults: index default, `buflen = 512`, `qlen = 32`, and one input and output port. `f_midi_alloc` validates port limits, allocates the flexible `struct f_midi`, assigns cable numbers, copies options, allocates the IN request FIFO, and installs USB function callbacks.

`f_midi_bind` registers the ALSA card/rawmidi device, assigns USB strings and two interfaces, autoconfigures bulk endpoints, dynamically builds the MIDI jack and endpoint class descriptor list based on configured port counts, and copies descriptors for full, high, and super speed.

`f_midi_set_alt` activates the MIDIStreaming interface. It configures and enables bulk IN/OUT endpoints, preallocates reusable IN requests into `in_req_fifo`, allocates and queues `qlen` OUT requests, and sets endpoint driver data.

OUT completion parses received four-byte USB-MIDI packets in `f_midi_handle_out_data`, derives cable and Code Index Number length, and forwards MIDI bytes to the matching ALSA input substream if that cable is open and triggered.

IN transmission starts from rawmidi output triggers. `f_midi_in_trigger` marks a port active and queues work; `f_midi_transmit` locks the transmit path and calls `f_midi_do_transmit`; `f_midi_transmit_byte` converts raw MIDI bytes, including running status and SysEx, into four-byte USB-MIDI packets. Completed IN requests are cycled through the FIFO and schedule more work.

Disable shuts down endpoints, frees queued IN requests, and drops active rawmidi output streams if USB cannot accept data.

## Dependencies

The file depends on kernel memory, device, workqueue, kfifo, and spinlock APIs; ALSA core/rawmidi APIs; USB gadget/composite descriptors and helper allocation routines; USB Audio and MIDI descriptor definitions; and `u_midi.h` for function option definitions.

## Integration Points

- USB composite registration is via `DECLARE_USB_FUNCTION_INIT(midi, f_midi_alloc_inst, f_midi_alloc)`.
- Host integration is a USB Audio/MIDIStreaming function with bulk endpoints and class-specific jack descriptors.
- ALSA integration creates a sound card and rawmidi device with duplex streams; the direction names are intentionally reversed relative to USB endpoint names because gadget naming is from the host viewpoint.
- Configfs integration exposes tunable port counts, buffer counts, ALSA card id/index, and interface string before the function is bound.
- `alloc_ep_req` and `free_ep_req` from USB function utilities manage request buffers.

## Risks

- `MAX_PORTS` is hard-limited to 16 by the four-bit USB-MIDI cable field. Descriptor generation and substream indexing rely on this limit.
- `f_midi_transmit_byte` implements nuanced MIDI framing, SysEx, real-time, and running-status behavior; small parser changes can corrupt USB-MIDI packets.
- The IN request FIFO is used as a reusable request ring. Request length is used as a busy marker; failures to reset or recycle requests can stall rawmidi writers.
- Configfs attributes are guarded by `opts->refcnt > 1`; allowing changes while active could desynchronize descriptors, ALSA ports, and request allocation.
- OUT packets with invalid or unsupported cable numbers are not deeply validated beyond array sizing assumptions; descriptor and port counts must remain consistent.
- Disable/free paths are split between USB function lifetime and rawmidi private-free lifetime through `free_ref`, so memory ownership changes need care.

## Test/Build Signals

- Build signals: successful compile with ALSA rawmidi and USB MIDI descriptor definitions, and no flexible-array allocation warnings for `in_ports_array`.
- Enumeration signals: host should see AudioControl and MIDIStreaming interfaces with the configured number of embedded jacks and matching bulk endpoints at FS/HS/SS.
- ALSA signals: binding should create a registered card named like `f_midi`/`MIDI Gadget` with configured rawmidi input/output port counts.
- Data-path signals: host-to-device USB-MIDI packets should arrive in ALSA rawmidi input substreams, and ALSA rawmidi output bytes should emerge as correctly framed USB-MIDI packets.
- Error-path signals: disconnect or endpoint reset should free OUT requests, recycle IN requests, drop blocked rawmidi output streams, and allow reactivation through `set_alt`.
