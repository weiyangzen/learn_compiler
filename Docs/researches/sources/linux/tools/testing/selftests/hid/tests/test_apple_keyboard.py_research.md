# Research: sources/linux/tools/testing/selftests/hid/tests/test_apple_keyboard.py

## Purpose

`tests/test_apple_keyboard.py` validates Apple keyboard handling through the `hid-apple` kernel driver. It models an Apple Wireless Keyboard and checks function-key translation, Fn-key state tracking, media/application key behavior, and release ordering edge cases through UHID and evdev.

## Important APIs/Data Structures

- `KERNEL_MODULE = base.KernelModule("apple", "hid-apple")` requests the Apple HID driver before tests run.
- `KbdData` is a small attribute container for custom report generation.
- `AppleKeyboard` extends `ArrayKeyboard`, embeds a multi-report Apple descriptor, sets Bluetooth VID/PID information, defaults to report ID 1, and implements `send_fn_state()` using report ID 17 vendor usage `0xff0003`.
- `TestAppleKeyboard` extends `TestArrayKeyboard`, creates `AppleKeyboard`, and defines specific Fn/function-key assertions.

## Control Flow

The base fixture loads `hid-apple`, creates the UHID device, waits for evdev readiness, and provides `self.uhdev`. Each test sends one or more keyboard array reports with `uhdev.event([...])` and optional Fn state reports with `send_fn_state()`. It then drains evdev events with `next_sync_events()`, logs decoded reports through `debug_reports()`, checks expected events with `assertInputEventsIn()`, and verifies current key state through `evdev.value[...]`.

Scenarios include a plain F4 generating `KEY_ALL_APPLICATIONS`, Fn+F4 generating `KEY_F4`, release-before-Fn and Fn-before-release orderings, multiple function keys with partial releases, switching Fn state while keys are held, and Fn+UpArrow producing `KEY_PAGEUP` rather than `KEY_UP`.

## Dependencies

The file depends on `test_keyboard.py` for `ArrayKeyboard` and `TestArrayKeyboard`, `base.py` for module loading, libevdev, hid-tools report creation, the `hid-apple` kernel module, UHID, udev, and evdev.

## Integration Points

It integrates a realistic Apple Bluetooth descriptor with the generic keyboard test base and the kernel's Apple-specific translation logic. The tests assert that HID reports produce Linux evdev keys such as `KEY_FN`, `KEY_F4`, `KEY_F6`, `KEY_ALL_APPLICATIONS`, `KEY_KBDILLUMUP`, `KEY_PAGEUP`, and `KEY_UP` in the expected states.

## Risks

The tests are tightly coupled to the descriptor, Apple driver mapping tables, and current evdev key names. Fn-state behavior is order-sensitive, so missing an intermediate report or reading events too early can produce misleading failures. The module import depends on `test_keyboard.py`, which is outside this work item but part of the local test package.

## Test/Build Signals

Signals include successful `hid-apple` load or a skip from the base fixture, creation of the Apple evdev node, expected press/release events for each scenario, stable evdev key values after event drains, and unchanged kernel taint after each test.
