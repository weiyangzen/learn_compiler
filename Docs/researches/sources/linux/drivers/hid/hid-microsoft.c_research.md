# Research: sources/linux/drivers/hid/hid-microsoft.c

## Purpose

This file implements quirks for selected Microsoft HID devices and compatible Bluetooth controllers. It fixes descriptors, remaps vendor-specific keyboard/presenter usages, filters duplicate or irrelevant usages, handles special keyboard events, and provides rumble for some Xbox-compatible Bluetooth controllers.

## Important APIs and data structures

- Quirk flags such as `MS_HIDINPUT`, `MS_ERGONOMY`, `MS_PRESENTER`, `MS_RDESC`, `MS_NOGET`, `MS_DUPLICATE_USAGES`, `MS_SURFACE_DIAL`, and `MS_QUIRK_FF` drive behavior.
- `struct ms_data` stores quirk bits, a HID device pointer, deferred force-feedback work, current weak/strong magnitudes, and an output report DMA buffer.
- `struct xb1s_ff_report` describes the Xbox Bluetooth rumble output report.
- HID callbacks include `ms_report_fixup`, `ms_input_mapping`, `ms_input_mapped`, `ms_event`, `ms_probe`, and `ms_remove`.

## Control flow

Probe allocates `ms_data`, stores quirk flags, sets HID core quirks such as `HID_QUIRK_NOGET` or `HID_QUIRK_INPUT_PER_APP`, parses the descriptor, starts HID hardware, and initializes force feedback when requested. Descriptor fixup corrects a known Wireless Desktop Receiver descriptor byte pattern. Input mapping delegates to ergonomics keyboard handling, presenter handling, and Surface Dial filtering based on quirk flags. Event handling manually decodes special Microsoft keyboard usages for keypad keys, wheel data, and function-key selector bytes. Force-feedback playback scales 16-bit rumble magnitudes to 0..100, stores them in `ms_data`, schedules work, and the worker sends an Xbox report through `hid_hw_output_report`. Removal stops HID hardware and cancels pending FF work.

## Dependencies

The driver depends on HID core callbacks, input mapping/event APIs, workqueues for deferred output report sending, devm allocation, Microsoft IDs from `hid-ids.h`, and the input force-feedback subsystem.

## Integration points

The device table covers USB Microsoft keyboards, receivers, presenter devices, Surface Dial over Bluetooth, Power Cover, and Bluetooth Xbox/8BitDo controller IDs. It integrates with hid-input by remapping special keys into standard Linux key codes, with HID descriptor fixup for one receiver, and with evdev FF through `input_ff_create_memless` for controller rumble.

## Risks

Several paths depend on exact descriptor or usage values, so small hardware revisions may evade quirks or be misclassified. `ms_event` uses a static `last_key` for one ergonomics usage, which is shared across devices. Force feedback is asynchronous; removal must cancel work before memory disappears. `ms_init_ff` logs but does not fail probe when FF setup fails, so a controller can appear without rumble.

## Test and build signals

Build signals include `module_hid_driver(ms_driver)`, the HID device table, report/input/event callback registration, and GPL metadata. Runtime signals include descriptor-fixup logs for Model 1028, correct special-key events for Microsoft keyboards and presenters, Surface Dial axes being ignored where intended, successful FF capability registration, and no queued work after removal.
