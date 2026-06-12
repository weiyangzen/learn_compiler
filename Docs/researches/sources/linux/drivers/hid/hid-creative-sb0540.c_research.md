# Research: sources/linux/drivers/hid/hid-creative-sb0540.c

## Purpose
This driver supports the Creative SB0540 infrared receiver by bypassing the normal HID input key mapping and translating raw six-byte receiver reports into Linux input key events using a LIRC-derived code table.

## Important APIs/Data Structures
- `creative_sb0540_key_table[]` maps table indexes to Linux key codes such as power, mute, volume, arrows, transport controls, menu keys, and numeric keys.
- `creative_sb0540_codes[]` contains the SB0540 remote control codes in the same order as `creative_sb0540_key_table[]`.
- `struct creative_sb0540` stores the input device, HID device, and mutable keymap exported through the input device keycode interface.
- `reverse()` reverses the bit order of a raw byte before code construction.
- `get_key()` searches the code table and returns the mapped key from the active keymap.
- Driver callbacks are `creative_sb0540_probe()`, `creative_sb0540_raw_event()`, `creative_sb0540_input_configured()`, and `creative_sb0540_input_mapping()`.

## Control Flow
`creative_sb0540_probe()` allocates driver data, forces HID input creation with `HID_QUIRK_HIDINPUT_FORCE`, stores the private state, parses the HID descriptor, and starts the HID hardware with default connections. During input setup, `creative_sb0540_input_configured()` attaches the per-device keymap to `input_dev`, enables `EV_KEY` and `EV_REP`, copies the default key table, sets key bits, and clears `KEY_RESERVED`.

Normal HID input mapping is suppressed by `creative_sb0540_input_mapping()` returning `-1`. Incoming raw reports are handled by `creative_sb0540_raw_event()`: it requires a six-byte report and an input claim, reverses `data[5]`, builds the complemented two-byte code, byte-swaps it to match the LIRC table format, resolves the key, and emits press/release plus `input_sync()`. Unknown or reserved codes are logged and otherwise ignored.

## Dependencies
- Linux HID core for device matching, driver data, raw-event callback, descriptor parse, and hardware start.
- Linux input core for key bitmaps, keycode storage, `input_report_key()`, and `input_sync()`.
- `hid-ids.h` for Creative Labs vendor and SB0540 product IDs.
- The report decoding semantics are derived from LIRC's `alsa_usb` Creative remote configuration and `hw_hiddev.c` receiver logic.

## Integration Points
- Registers HID driver `creative-sb0540` for `USB_VENDOR_ID_CREATIVELABS` / `USB_DEVICE_ID_CREATIVE_SB0540`.
- Publishes a standard input device with configurable keycodes via `input_dev->keycode`, `keycodesize`, and `keycodemax`.
- Leaves reports available to hidraw and hiddev because `raw_event()` returns zero after injecting input events.
- Intercepts input mapping so the HID core does not create a conflicting automatic keymap.

## Risks
- The key table and code table must stay exactly aligned; any insertion or deletion corrupts all later mappings.
- Only `data[5]` from six-byte reports is decoded, so firmware variants with different report size or layout will not work.
- Unknown codes are logged through `hid_err()`, which may be noisy for unsupported buttons or spurious receiver data.
- The raw-event path emits instantaneous press/release pairs and does not model held keys except through input repeat behavior.
- `get_key()` returns `0` for unknown codes, which is treated as invalid; future valid mapping to key code zero would be indistinguishable.

## Test/Build Signals
- Build requires HID and input key constants used by the table.
- Probe success is indicated by successful HID parse and `hid_hw_start()`.
- Runtime validation requires pressing each supported remote key and observing matching evdev events, especially transport, volume, directional, menu, and numeric buttons.
- Regression tests should verify that raw six-byte samples decode to expected `creative_sb0540_codes[]` entries and that `KEY_RESERVED` entries are not exposed.
