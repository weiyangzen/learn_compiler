# Research: sources/linux/include/linux/platform_data/leds-lp55xx.h

## Purpose
Defines shared platform data for TI/National LP55xx LED controllers, including per-channel descriptors, engine program hooks, and clock/source configuration.

## Important APIs and Data Structures
- Data structures: `struct lp55xx_led_config`, `struct lp55xx_predef_pattern`, `struct lp55xx_platform_data`.
- Enums: `enum lp8501_pwr_sel`.
- Macros/constants: `LP55XX_CLOCK_AUTO`, `LP55XX_CLOCK_INT`, `LP55XX_CLOCK_EXT`, `LP55XX_MAX_GROUPED_CHAN`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- `struct lp55xx_led_config` notable fields include `name`, `default_trigger`, `chan_nr`, `led_current`, `max_current`, `num_colors`, `max_channel`, `color_id`; these are the fields most likely to define the driver contract.
- `struct lp55xx_predef_pattern` notable fields include `r`, `g`, `b`, `size_r`, `size_g`, `size_b`; these are the fields most likely to define the driver contract.
- `struct lp55xx_platform_data` notable fields include `led_config`, `num_channels`, `label`, `clock_mode`, `charge_pump_mode`, `enable_gpiod`, `patterns`, `num_patterns`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header directly includes `<linux/gpio/consumer.h>`, `<linux/led-class-multicolor.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/leds-lp55xx.h` is included by legacy board files, platform-device setup code, or the matching LED driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
