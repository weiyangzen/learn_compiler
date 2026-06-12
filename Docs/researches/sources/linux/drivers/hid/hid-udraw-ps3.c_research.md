# Research: sources/linux/drivers/hid/hid-udraw-ps3.c

## Purpose
Implements a custom HID driver for the THQ PS3 uDraw tablet, splitting one raw 27-byte report stream into separate joypad, touchpad, pen tablet, and accelerometer input devices.

## Important APIs/Data Structures
- `struct udraw`: holds four input devices, the HID device, and last touch coordinates for two-finger smoothing.
- `udraw_raw_event()`: decodes raw reports into joypad buttons/dpad, touch coordinates, pen pressure/position, and accelerometer axes.
- `allocate_and_setup()`: common input device allocation and metadata setup.
- `udraw_setup_touch()`, `udraw_setup_pen()`, `udraw_setup_accel()`, and `udraw_setup_joypad()`: configure input capabilities.
- `udraw_open()` / `udraw_close()`: bridge input open/close to `hid_hw_open()` / `hid_hw_close()`.

## Control Flow
Probe allocates driver data, initializes touch state, parses the HID descriptor, creates four managed input devices, registers them, and starts HID with hidraw plus driver raw-event delivery. Each 27-byte raw report is decoded: buttons and dpad go to the joypad device, finger/two-finger data goes to the touchpad device, pen proximity/pressure goes to the pen device, and accelerometer bytes go to the accelerometer device. Reports are still allowed through for hidraw/hiddev by returning `0`.

## Dependencies
- HID core raw-event and probe callbacks.
- Linux input subsystem and absolute-axis/key/property configuration.
- THQ VID/PID constants from `hid-ids.h`.

## Integration Points
- Exposes multiple logical input devices from one HID interface instead of relying on generic descriptor mapping.
- Maintains hidraw access via `HID_CONNECT_HIDRAW`.
- Uses input device open/close callbacks to manage HID hardware access according to consumers.

## Risks
- Raw report parsing is fixed to length 27 and exact byte offsets; unknown firmware variants will be ignored or decoded incorrectly.
- `clamp_accel()` appears to scale after integer division by a large denominator, which may collapse accelerometer values unexpectedly.
- `input_register_device(a) || ...` loses precise positive/negative return identity and can leave already registered managed devices if a later registration fails.
- Two-finger handling intentionally approximates unreliable hardware behavior and may still produce coordinate jumps.

## Test/Build Signals
- Build validates HID/input APIs and device IDs.
- Runtime validation requires checking four input nodes, raw event decoding, and hidraw availability on actual PS3 uDraw hardware.
