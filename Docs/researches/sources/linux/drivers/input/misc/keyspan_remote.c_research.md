# Research: sources/linux/drivers/input/misc/keyspan_remote.c

## Purpose
`keyspan_remote.c` is a USB input driver for the Keyspan DMR/UIA-11 remote. It receives interrupt URB packets, decodes the remote's pulse-encoded bitstream, and reports button press/release pairs through the Linux input subsystem.

## Important APIs/Data Structures
`keyspan_key_table[]` maps the remote's 5-bit button codes to Linux key codes. `struct usb_keyspan` owns USB and input objects, coherent interrupt buffer, interrupt URB, device names, keymap, and decode state. `struct bit_tester` accumulates raw bits across 8-byte packets, and `struct keyspan_message` holds decoded system, button, and toggle fields.

## Control Flow
Probe finds an interrupt-in endpoint, allocates driver state, an input device, coherent DMA buffer, and URB, sends three USB control messages to configure the remote, builds device names and input capabilities, fills the interrupt URB, and registers the input device. Opening the input device submits the URB; closing kills it. URB completion optionally dumps raw data, advances the staged decoder, and resubmits unless the device is gone. The decoder searches for non-gap data, then a sync pattern, then decodes system bits, button bits, toggle, and stop marker; a changed toggle emits a press and immediate release.

## Dependencies
The file depends on the USB core, USB input helpers, coherent DMA allocation, interrupt URBs, Linux input key reporting, and the module parameter API for `debug`. It matches USB vendor `0x06CD` and product `0x0202`.

## Integration Points
It registers as a USB driver and exposes a keymap-enabled input device with `EV_KEY` and `EV_MSC/MSC_SCAN`. The input open/close callbacks control URB lifetime, which ties input consumers directly to USB traffic. The `debug` module parameter integrates with runtime logging.

## Risks
The bitstream parser is stateful across multiple packets; lost packets or malformed sequences reset decode state and may drop a button event. Button bounds rely on valid 5-bit decoded values matching `keyspan_key_table[]`. The driver emits momentary press/release pairs based on toggle changes, so repeated identical toggle frames are intentionally ignored. Manual cleanup paths and disconnect handling must keep URB, input, and coherent buffer lifetimes aligned.

## Test/Build Signals
Build signals are USB, input, and DMA-capable USB driver compilation. Runtime signals include successful endpoint discovery, successful setup control messages, input registration with the expected key bits, URB resubmission after packets, debug raw-byte dumps when enabled, and decoded `MSC_SCAN` plus key events for each remote button.
