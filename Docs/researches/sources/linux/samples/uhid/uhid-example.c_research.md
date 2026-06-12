# Research: sources/linux/samples/uhid/uhid-example.c

## Purpose
Emulate a simple three-button mouse with wheel and LED output reports through `/dev/uhid`.

## Important APIs/Data Structures
Defines a HID report descriptor `rdesc`, uses `struct uhid_event`, event types `UHID_CREATE`, `UHID_DESTROY`, `UHID_INPUT`, `UHID_OUTPUT`, and terminal/poll state. Button and movement state are stored in file-scope booleans/chars.

## Control Flow
Main sets stdin noncanonical mode, opens `/dev/uhid` or a supplied path, creates the UHID device, then polls stdin and the UHID fd. Keyboard input toggles buttons or sends relative movement/wheel reports; UHID events are logged and LED output reports are decoded. On quit or error it destroys the device.

## Dependencies
Requires UHID kernel support, a writable UHID character device, and `<linux/uhid.h>`.

## Integration Points
Bridges userspace HID emulation, evdev-visible input behavior, and UHID output reports from the kernel HID stack.

## Risks
The program changes terminal mode without restoring the original settings. It is intended to run as root and creates a real input device.

## Test/Build Signals
Builds as `uhid-example`; runtime success is a created input device and logged `UHID_START/OPEN/OUTPUT` events.
