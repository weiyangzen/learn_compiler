# Research: sources/linux/drivers/hid/hid-google-hammer.c

## Purpose
`hid-google-hammer.c` supports Google Hammer/Whiskers-style Chromebook detachable keyboards. It combines Chrome EC base-attach state with HID keyboard folded-state events to report tablet mode, exposes keyboard backlight control through the LED class, and integrates Vivaldi function-row metadata.

## Important APIs/data structures
`struct cbas_ec` stores the shared Chrome Base Attached Switch state, input device, base-present/folded booleans, and EC notifier. Static spinlock and mutex protect state and registration. `struct hammer_kbd_leds` stores a LED class device, HID device, and two-byte output buffer. `hammer_driver` uses `vivaldi_feature_mapping`, a custom input mapping to suppress folded usage, and an event callback for folded-state changes.

## Control flow
The platform side registers `cbas_ec_driver`, queries whether the EC supports base switches, allocates a `SW_TABLET_MODE` input device, seeds base state, registers an EC notifier, and updates tablet mode on switch events or resume. The HID side parses and starts the keyboard, adds devm cleanup for `hid_hw_stop()`, forces always-poll/open behavior when a folded usage exists, reads the initial folded state through a raw GET_REPORT, registers a keyboard-backlight LED when the brightness output usage exists, and handles folded events in `.event`. Removal closes polling and forces tablet mode when a base with folded-event support disappears.

## Dependencies
The file depends on HID core APIs, Chrome EC MKBP commands/notifiers, platform driver registration, input switch support, LED class APIs, Vivaldi HID helpers, ACPI/OF matching, unaligned little-endian helpers, spinlocks, mutexes, and PM wakeup helpers.

## Integration points
It registers both a platform driver named `cbas_ec` and a HID driver named `hammer`. HID IDs cover multiple Google USB keyboard/base products and the Vivaldi group for Eel. The platform side exposes the tablet-mode switch, while the HID side supplies folded events and backlight output. Vivaldi attributes are exported through `vivaldi_attribute_groups`.

## Risks
The global `cbas_ec` singleton means only one EC tablet-mode switch instance can be active. Tablet-mode correctness depends on merging two asynchronous sources: EC base attachment and HID folded state. Raw reading of folded state assumes report ID 0 and directly walks fields. LED brightness sends a two-byte output report and falls back to raw request only on `-ENOSYS`; other transport errors are logged. Remove intentionally reports tablet mode when the base disappears, which is conservative but can affect unusual disconnect paths.

## Test/build signals
Build requires HID, Chrome EC protocol headers, LED class, input, ACPI/OF as configured, and Vivaldi common support. Runtime signals include a registered "Whiskers Tablet Mode Switch", correct `SW_TABLET_MODE` updates on attach/detach/fold/unfold/resume, LED class device `hammer::kbd_backlight`, and Vivaldi attributes on applicable devices. Fault tests should cover EC query errors, notifier registration failure, raw folded-state read failure, LED output failure, and duplicate platform-device probe returning busy.
