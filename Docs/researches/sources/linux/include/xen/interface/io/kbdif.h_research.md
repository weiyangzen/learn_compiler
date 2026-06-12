# Research: sources/linux/include/xen/interface/io/kbdif.h

## Purpose
This header defines the Xen virtual keyboard, pointer, and multi-touch event ABI. It covers XenStore feature negotiation, event packet layouts, and the shared page containing input and output event rings.

## Important APIs/Data Structures
Event types are `XENKBD_TYPE_MOTION`, `XENKBD_TYPE_KEY`, `XENKBD_TYPE_POS`, and `XENKBD_TYPE_MTOUCH`. Multi-touch subtypes are `XENKBD_MT_EV_*`. XenStore field-name macros define disable-keyboard, disable-pointer, absolute pointer, raw pointer, multi-touch, ring grant, event channel, dimensions, contact count, and unique ID fields. Event structs include `xenkbd_motion`, `xenkbd_key`, `xenkbd_position`, `xenkbd_mtouch`, and unions `xenkbd_in_event` and `xenkbd_out_event`. `struct xenkbd_page` carries in/out producer and consumer indexes.

## Control Flow
Backend publishes supported features and dimensions; frontend requests selected capabilities and provides a granted shared page plus event channel. Backend produces input events into the in ring; frontend consumes them and translates to OS input events. No concrete out events are currently defined, and out events may be sent only if requested by backend.

## Dependencies
The header is self-contained aside from fixed-width integer types and XenBus/XenStore conventions. Keycodes are specified as Linux `KEY_*` values.

## Integration Points
It integrates with XenStore, event channels, the legacy framebuffer dimensions for absolute pointer interpretation, and guest input subsystems. Raw pointer coordinates use a fixed `[0, 0x7fff]` range.

## Risks
Feature requests are ineffective if not advertised by backend. Contact IDs must stay within the negotiated contact count and may be reused only after `UP`. Unknown in events should be ignored, but unknown out events are backend errors.

## Test/Build Signals
Build signals are fixed 40-byte event unions and ring offset calculations. Runtime tests should cover relative motion, absolute position, key press/release, raw pointer mode, multi-touch sequences, and ring wrap-around.
