# Research: sources/linux/drivers/hid/hid-apple.c

## Purpose
This driver provides Apple HID quirks for keyboards, pointing devices, batteries, and keyboard backlights. Its main responsibilities are Fn-key translation, ISO/JIS descriptor fixes, modifier-key swapping, Apple numlock emulation, Mighty Mouse mapping fixes, Magic Keyboard battery polling, and Apple keyboard-backlight LED registration.

## Important APIs/Data Structures
- Module parameters `fnmode`, `iso_layout`, `swap_opt_cmd`, `swap_ctrl_cmd`, and `swap_fn_leftctrl` control runtime key translation behavior.
- Quirk bits such as `APPLE_HAS_FN`, `APPLE_ISO_TILDE_QUIRK`, `APPLE_MIGHTYMOUSE`, `APPLE_INVERT_HWHEEL`, `APPLE_NUMLOCK_EMULATION`, `APPLE_RDESC_BATTERY`, `APPLE_BACKLIGHT_CTL`, `APPLE_MAGIC_BACKLIGHT`, and `APPLE_DISABLE_FKEYS` are stored in `id->driver_data`.
- `struct apple_sc` is the main per-device state: HID device, quirk mask, Fn state, whether Fn was discovered, pressed numlock bitmap, battery timer, and backlight state.
- `struct apple_key_translation` defines key translation tables for Apple Fn behavior, Touch Bar F-key behavior, ISO swap, modifier swaps, and PowerBook numlock emulation.
- Backlight support uses `struct apple_sc_backlight`, `struct apple_backlight_config_report`, `struct apple_backlight_set_report`, and `struct apple_magic_backlight`.
- Core callbacks include `apple_report_fixup()`, `apple_probe()`, `apple_remove()`, `apple_event()`, `apple_input_mapping()`, `apple_input_mapped()`, and `apple_input_configured()`.

## Control Flow
On probe, the driver allocates `struct apple_sc`, stores the matched quirks, parses the descriptor, and starts HID hardware. Optional probe-time paths start a battery polling timer, initialize legacy keyboard backlight control, or initialize Magic backlight LED control. Descriptor fixup runs before parsing and patches known broken JIS keyboard logical maxima and Magic Keyboard battery descriptors. During input mapping, vendor Fn usages are remapped to `KEY_FN` and extra translated keys are enabled on the input device. During normal events, `apple_event()` handles horizontal-wheel inversion and delegates key events to `hidinput_apple_event()`. That function applies optional Fn/Control, ISO, Option/Command, and Control/Command swaps, tracks Fn state, selects the proper Apple translation table by product ID, applies `fnmode`, and optionally applies numlock emulation before emitting translated input events with scan codes.

## Dependencies
- Uses HID core APIs for report fixups, descriptor parsing, event callbacks, raw report requests, and driver matching.
- Uses Linux input key codes and bitmaps for key capability setup and event translation.
- Uses timers and jiffies for periodic Magic Keyboard battery fetching when `CONFIG_HID_BATTERY_STRENGTH` is enabled.
- Uses the LED class subsystem for keyboard backlight devices.
- Depends on Apple USB and Bluetooth product IDs from `hid-ids.h` and LED naming definitions from `dt-bindings/leds/common.h`.

## Integration Points
- Registered as the broad `apple` HID driver for many Apple USB and Bluetooth keyboards, trackpad/keyboard composite devices, Mighty Mouse, Magic Keyboards, and the Touch Bar backlight HID endpoint.
- Integrates with the HID parser through `report_fixup()` to repair descriptors before normal HID interpretation.
- Integrates with the input subsystem by altering key capabilities and translating key events while preserving scan-code events via `MSC_SCAN`.
- Integrates with HID battery reporting by issuing periodic `GET_REPORT` requests for devices using the battery descriptor quirk.
- Integrates with LED class devices through `apple::kbd_backlight` and Magic keyboard backlight LED registration.
- Shares the Touch Bar backlight product ID with a separate backlight-oriented driver path, using collection/report shape checks to ensure only the right endpoint is treated as Magic backlight.

## Risks
- The key-translation matrix is product- and quirk-heavy; adding a new Apple keyboard ID with the wrong table or quirk set can change user-visible keys.
- `fnmode=3` auto behavior changes depending on non-Apple keyboard detection and `APPLE_DISABLE_FKEYS`, so device-name matching affects default F-key semantics.
- Descriptor fixups rely on exact report sizes and byte offsets. Descriptor changes in firmware can bypass fixes or patch the wrong bytes if conditions become stale.
- Backlight raw reports assume specific report IDs, field counts, versions, and report structures; unexpected firmware responses return errors or may leave backlight state unchanged.
- Battery polling is timer-based and only active under battery-strength configuration; failure to fetch reports is treated as a stop condition.
- Modifier swapping and Fn swapping can interact, so regression tests must cover combined module-parameter settings rather than each setting alone.

## Test/Build Signals
- Build signal: the file should compile with HID, input, timer, LED, and optional HID battery support.
- Runtime signal: Apple keyboards should expose expected translated function/media keys under each `fnmode` setting.
- Runtime signal: ISO/JIS devices should produce correct grave/102nd-key behavior and parse without descriptor logical-maximum errors.
- Runtime signal: Mighty Mouse devices should report correct button ordering and horizontal wheel direction.
- Runtime signal: Magic Keyboard battery-capable USB devices should refresh battery capacity after probe and timer ticks.
- Runtime signal: supported keyboard backlights should register an LED class device and accept brightness changes without HID raw-request errors.
