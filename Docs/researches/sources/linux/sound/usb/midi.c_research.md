# Research: sources/linux/sound/usb/midi.c

## Purpose
`midi.c` implements the ALSA USB MIDI 1.0 helper layer. It detects MIDI endpoints, creates ALSA rawmidi devices and substreams, translates between raw MIDI bytes and USB MIDI packets for standard and vendor-specific protocols, manages input/output URBs, and handles suspend, resume, disconnect, and error recovery.

## Important APIs/Data Structures
- `__snd_usbmidi_create()` is the main exported constructor; `snd_usbmidi_create()` wraps it in `midi.h`.
- `snd_usbmidi_input_start()`, `snd_usbmidi_input_stop()`, `snd_usbmidi_disconnect()`, `snd_usbmidi_suspend()`, and `snd_usbmidi_resume()` are exported lifecycle helpers.
- `struct snd_usb_midi` is the top-level per-interface state: USB/card/interface pointers, quirk, rawmidi object, protocol ops, endpoint array, open counts, disconnect locks, error timer, and Roland mode control.
- `struct snd_usb_midi_in_endpoint` owns input URBs and per-cable input substreams.
- `struct snd_usb_midi_out_endpoint` owns output URBs, active/drain bitmaps, output work, per-cable state machines, and drain waitqueue.
- `struct usb_protocol_ops` abstracts protocol-specific input parsing and output packet generation.
- Protocol implementations cover standard USB MIDI, Midiman, M-Audio running-status workaround, QinHeng CH345 SysEx workaround, CME, AKAI, Novation, raw bytes, FTDI, Tascam US-122L, and Emagic.

## Control Flow
Creation allocates `struct snd_usb_midi`, initializes locks/timers, selects protocol operations based on the USB audio quirk, detects endpoints and cable masks, creates the ALSA rawmidi device with the required input/output port counts, creates endpoint URBs, initializes substream names, and links the MIDI instance into the card list.

Input starts when an input substream is opened and at least one input stream is active. Input URB completion parses USB data through the selected protocol's `input()` callback, delivers bytes to triggered ALSA rawmidi substreams, and resubmits the URB. Recoverable USB errors set a delayed retry timer.

Output starts when a rawmidi output substream is triggered. The trigger marks the port active and queues high-priority work. The work scans available URBs, asks the protocol `output()` callback to fill the buffer, submits non-empty URBs, and tracks active bits. Completion clears active/drain bits, wakes drains, handles errors, and queues more output.

Disconnect marks the instance disconnected under locks, shuts down the error timer, cancels output work, kills all URBs, runs protocol finish hooks, wakes drain waiters, and frees endpoint resources.

## Dependencies
- ALSA rawmidi, sequencer port metadata, controls, and card APIs.
- Linux USB bulk/interrupt URB APIs and descriptor helpers.
- USB Audio/MIDI class descriptor definitions from `<linux/usb/audio.h>` and `<linux/usb/midi.h>`.
- USB audio local headers: `usbaudio.h`, `midi.h`, `power.h`, and `helper.h`.
- Quirk types and data supplied by the USB audio quirk table or special drivers such as `ua101.c`.

## Integration Points
The file is used by the main USB audio driver and by special USB audio drivers that need rawmidi support. It exposes ALSA rawmidi devices to userspace, names sequencer ports for known products, handles Roland alternate-setting input mode through an ALSA mixer control, and cooperates with USB autosuspend by taking an interface reference after successful creation.

## Risks
- Vendor protocol parsers are highly device-specific and can drop or misframe MIDI bytes if quirks are wrong.
- Endpoint detection depends on descriptor correctness but contains many fallbacks; incorrect cable masks can create missing or unusable ports.
- URB completion, output work, timer retry, drain, suspend, and disconnect paths share state, so lock ordering and disconnected checks are critical.
- Output state-machine bugs can corrupt SysEx packetization or running MIDI channel messages.
- The file contains large static product-port metadata that can become stale as devices are added.

## Test/Build Signals
Build signals include exported symbols resolving for USB audio and special drivers. Runtime signals include rawmidi devices with correct input/output port counts, correct substream names, successful MIDI byte loopback for each protocol family, no URB resubmit storms after unplug, functioning suspend/resume, and valid Roland input mode switching on matching devices.
