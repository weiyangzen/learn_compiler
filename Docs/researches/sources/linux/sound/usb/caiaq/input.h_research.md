# Research: sources/linux/sound/usb/caiaq/input.h

## Purpose
Declares optional CAIAQ Linux input support entry points.

## Important APIs/data structures
Provides `snd_usb_caiaq_input_dispatch`, `snd_usb_caiaq_input_init`, `snd_usb_caiaq_input_disconnect`, and `snd_usb_caiaq_input_free`.

## Control flow
No implementation flow. The functions are called from EP1 reply dispatch, device setup, disconnect, and card-free paths.

## Dependencies
Requires `struct snd_usb_caiaqdev` declaration through include ordering.

## Integration points
Used by `device.c` inside `CONFIG_SND_USB_CAIAQ_INPUT` guards. `input.c` implements the actual Linux input device and EP4 URB handling.

## Risks
The header is unconditional, but implementation may not be linked when the Kconfig input option is disabled; call sites must remain guarded.

## Test/build signals
Build signals are successful CAIAQ builds with input enabled and disabled. Runtime signal is EP1 input events forwarded only when an input device exists.
