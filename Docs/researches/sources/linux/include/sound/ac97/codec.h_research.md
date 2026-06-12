# Research: sources/linux/include/sound/ac97/codec.h

## Purpose

This header defines the new-style ALSA AC97 codec bus device and driver interface. It provides codec ID matching helpers, codec device/driver structures, registration APIs, and driver-data/platform-data accessors.

## Important APIs/data structures

- `AC97_ID()` and `AC97_DRIVER_ID()`: helpers for composing 32-bit vendor IDs and match-table entries from AC97 vendor ID1/ID2 halves and masks.
- `struct ac97_id`: match entry with significant ID bits, mask, and driver-private data.
- `struct ac97_codec_device`: AC97 codec bus device with embedded `struct device`, sensed vendor ID, codec number on the link, BIT_CLK clock, and owning `struct ac97_controller`.
- `struct ac97_codec_driver`: AC97 codec driver with embedded `struct device_driver`, `probe`, `remove`, optional `shutdown`, and `id_table`.
- Conversion/access helpers: `to_ac97_device()`, `to_ac97_driver()`, `ac97_codec_dev2dev()`, `ac97_get_drvdata()`, and `ac97_set_drvdata()`.
- Registration/platform APIs: `snd_ac97_codec_driver_register()`, `snd_ac97_codec_driver_unregister()`, and `snd_ac97_codec_get_platdata()`.

## Control flow

An AC97 controller discovers codecs on an AC-link and creates `struct ac97_codec_device` instances. Codec drivers declare `struct ac97_id` tables using the ID macros and register with `snd_ac97_codec_driver_register()`. The bus matches a device when masked vendor ID bits equal the table ID, calls the driver's probe callback, and later calls remove or shutdown during unbind or system shutdown. Drivers use the inline helpers to move between AC97 objects and the generic device model.

## Dependencies

The header depends on Linux device-model definitions and forward-declares `struct ac97_controller` and `struct clk`. Driver registration is available when `CONFIG_AC97_BUS_NEW` is enabled; otherwise registration/unregistration compile to success/no-op stubs.

## Integration points

It integrates AC97 codec drivers with the Linux driver core, ALSA AC97 bus controller code, clock handling for codec BIT_CLK, platform data, and legacy compatibility via `compat.h`. Controllers and codecs share the `ac97_controller` relationship to access the same AC-link.

## Risks

The match description in the comment shifts vendor IDs by 8, while the macros compose two 16-bit halves into 32 bits; maintainers should trust the actual macro and bus implementation when adding IDs. Disabled-bus registration returning success can hide missing `CONFIG_AC97_BUS_NEW` if higher-level code expects a real bus. Codec drivers must not assume more than the documented 0-to-4 codec numbering on an AC-link.

## Test/build signals

Build signals include AC97 bus enabled and disabled configurations and codec drivers using `module_ac97_codec_driver`-style registration if present elsewhere. Runtime signals include discovered codec devices with correct vendor IDs, successful driver matching/probe, usable BIT_CLK, correct driver data storage, and valid platform data returned to codec drivers.
