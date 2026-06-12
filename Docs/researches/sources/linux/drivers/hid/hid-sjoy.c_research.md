# Research: sources/linux/drivers/hid/hid-sjoy.c

## Purpose

`hid-sjoy.c` supports WiseGroup/SmartJoy PS2-to-USB adapter variants and, when enabled by configuration, adds rumble force-feedback support. It also applies HID quirks needed by several multi-input or no-get-report adapters.

## Important APIs/Data Structures

- `struct sjoyff_device` stores the output report used for rumble commands.
- `hid_sjoyff_play()` converts Linux rumble magnitudes to the adapter's output-report fields.
- `sjoyff_init()` validates output reports, initializes motors to off, and registers memless force feedback for each input device.
- The `CONFIG_SMARTJOYPLUS_FF` guard compiles force-feedback support in or replaces it with a no-op.
- `sjoy_probe()` applies per-device HID quirks, parses the descriptor, starts hardware without generic HID FF connection, and calls `sjoyff_init()`.
- `sjoy_devices[]` lists multiple WiseGroup and Play.com USB adapter IDs with quirk bits.

## Control Flow

Probe ORs `id->driver_data` into `hdev->quirks`, parses the report descriptor, and starts HID with `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF` so this driver can provide its own memless force feedback. If force feedback is configured, `sjoyff_init()` walks HID input devices and advances through output reports in parallel. It verifies each report has at least one field and three values, allocates one `sjoyff_device`, initializes report values to command ID and zeroed motors, sends the initial output report, sets `FF_RUMBLE`, and registers `hid_sjoyff_play()` as the playback callback. Playback scales the strong motor to 0..255 and converts the weak motor to on/off before sending `HID_REQ_SET_REPORT`.

## Dependencies

The driver depends on HID core, the Linux input force-feedback API, output reports, and device IDs from `hid-ids.h`. Rumble support depends on `CONFIG_SMARTJOYPLUS_FF`.

## Integration Points

The driver integrates with HID probe/start for adapter quirks and with evdev force feedback through `input_ff_create_memless()`. User space sees normal joystick input devices and, when configured, an `FF_RUMBLE` capability.

## Risks

Force-feedback initialization assumes an output report ordering that corresponds to the input-device list; mismatches cause missing or wrong-device rumble. Some devices skip output reports or use multi-input quirks, so report availability differs by model. If allocation succeeds for earlier inputs and later initialization fails, already registered memless devices are managed by input cleanup but the per-device allocations must remain tied to FF lifetime. Without `CONFIG_SMARTJOYPLUS_FF`, the driver silently has no rumble support.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_SMARTJOYPLUS_FF`. Runtime signals include adapter-specific HID quirks being applied, multi-input adapters exposing distinct input devices, output report validation succeeding on supported SmartJoy hardware, `FF_RUMBLE` appearing in evdev capabilities, and rumble effects changing the adapter output report fields.
