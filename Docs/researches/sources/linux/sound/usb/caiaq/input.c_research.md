# Research: sources/linux/sound/usb/caiaq/input.c

## Purpose
Implements Linux input-event support for CAIAQ/Native Instruments controllers: keys, pedals, knobs, encoders, faders, jog wheels, Maschine pads, and EP4 event streams.

## Important APIs/data structures
Exports `snd_usb_caiaq_input_dispatch`, `snd_usb_caiaq_input_init`, `snd_usb_caiaq_input_disconnect`, and `snd_usb_caiaq_input_free`. Uses product-specific keycode arrays, ERP decoder, EP4 URB, Traktor S4/Maschine dispatch helpers, and input device abs/key capabilities.

## Control flow
Init allocates an input device, fills identity/capabilities by USB product ID, optionally allocates EP4 URB, enables auto messages, and registers the input device. EP1 dispatch handles analog, ERP, and IO messages. EP4 completion handles Traktor X1, S4, and Maschine bulk messages, reports events, and requeues. Open/close submit or kill EP4 for devices that use it.

## Dependencies
Depends on Linux input and USB APIs, ALSA core/PCM headers, `device.h`, and command helper `snd_usb_caiaq_set_auto_msg`.

## Integration points
Compiled only with `CONFIG_SND_USB_CAIAQ_INPUT`. `device.c` calls init/disconnect/free and forwards EP1 input replies.

## Risks
Many byte offsets are product firmware contracts. Some paths check minimum lengths, but malformed short blocks can still reduce reported data. Input unregister/free are split; double handling must preserve `input_dev` and `ep4_in_urb` state.

## Test/build signals
Signals include input device registration per supported controller, correct event reports from EP1/EP4, auto-message setup success, and no URB requeue after disconnect.
