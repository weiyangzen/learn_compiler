# Research: sources/linux/drivers/hid/hid-prodikeys.c

## Purpose

This driver supports the Creative Labs Prodikeys PC-MIDI keyboard. It provides both extra multimedia/application keys through the input subsystem and a virtual ALSA rawmidi input device that converts HID musical-key reports into MIDI note events. It also exposes sysfs controls for MIDI channel, sustain duration, and octave shift.

## Important APIs and Data Structures

`struct pcmidi_snd` is the per-device state. It stores the HID device, USB interface number, output report 6, extra-key input device pointer, MIDI mode and settings, sustain timers, function state, last extra-key map, rawmidi locking and trigger state, ALSA card, rawmidi device, and input substream.

`struct pcmidi_sustain` represents one delayed note-off event with a timer and saved MIDI status/note/velocity. Up to `PCMIDI_SUSTAINED_MAX` delayed note releases can be pending.

Important functions include sysfs show/store callbacks for `channel`, `sustain`, and `octave`; `pcmidi_send_note()` for rawmidi delivery; `pcmidi_handle_report1()`, `pcmidi_handle_report3()`, and `pcmidi_handle_report4()` for HID report conversion; `pcmidi_snd_initialise()` and `pcmidi_snd_terminate()` for ALSA lifecycle; `pk_report_fixup()`, `pk_input_mapping()`, `pk_raw_event()`, `pk_probe()`, and `pk_remove()` for HID integration.

## Control Flow

Probe requires a USB HID device, reads the USB interface number, allocates `pcmidi_snd`, parses HID, reapplies `HID_QUIRK_NOGET` when requested by the id table, starts HID, and initializes the ALSA rawmidi side only for interface 1.

ALSA initialization creates a sound card and low-level device, creates one rawmidi input stream, registers rawmidi input callbacks, creates sysfs attributes, initializes spinlock and sustain timers, finds output report id 6, sends an operational-state output report, and registers the card.

Raw HID reports on interface 1 are intercepted. Report 1 handles QWERTY MIDI-mode shortcuts such as octave down and sustain toggle. Report 3 converts musical key pairs into MIDI note-on and note-off messages, applying channel and octave settings and optionally delaying note-off through sustain timers. Report 4 handles application/multimedia keys, function lock, MIDI mode toggle, octave up, and reports make/break events to the extra input device.

Removal stops sustain timers, removes sysfs files, disconnects/frees the ALSA card when closed, stops HID hardware, and frees driver state.

## Dependencies

The driver depends on USB HID, HID core, mutex/spinlock/timer facilities, Linux input keys, ALSA core and rawmidi, module parameters from ALSA initval, and Creative Labs ids from `hid-ids.h`. It requires the device to be USB because it inspects `struct usb_interface`.

## Integration Points

The HID id table binds `USB_DEVICE_ID_PRODIKEYS_PCMIDI` and applies `PK_QUIRK_NOGET`. `pk_report_fixup()` repairs a known report descriptor count for report 4. `pk_input_mapping()` discovers the Microsoft vendor page on interface 1 and adds extra key capabilities to the input device. ALSA user space receives raw MIDI input from the virtual PC-MIDI card, while sysfs attributes on the HID device tune channel, sustain, and octave.

## Risks

The driver is interface-number sensitive and initializes MIDI only on interface 1. Report parsing uses hard-coded bit masks and note offsets, so descriptor or firmware variants can break mappings. `pcmidi_in_trigger()` assigns the trigger flag as a whole value even though note sending tests a bit by substream number; changes should check the intended bit semantics. Sustain timers can drop delayed note-offs when all slots are in use. Sysfs stores return `strlen(buf)` rather than `count`, which is legacy behavior to preserve carefully.

## Test and Build Signals

Build requires ALSA rawmidi and USB HID support. Runtime validation includes descriptor fixup logging, ALSA card/rawmidi device registration, sysfs channel/sustain/octave read-write bounds, MIDI note-on/off generation from musical keys, delayed note-off behavior with sustain enabled, extra application keys on interface 1, function lock output reports, and clean removal without active timer leaks.
