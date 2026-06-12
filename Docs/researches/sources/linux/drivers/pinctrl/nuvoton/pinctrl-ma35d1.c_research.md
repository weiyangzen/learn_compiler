# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-ma35d1.c

## Purpose
This file is the MA35D1 SoC-specific pin table and platform-driver wrapper for the common MA35 pinctrl implementation. It enumerates MA35D1 pins, their MFP register locations, and their mux alternatives, then binds compatible `nuvoton,ma35d1-pinctrl` to `ma35_pinctrl_probe()`.

## Important APIs and Data Structures
- `ma35d1_pins`: array of 224 `struct pinctrl_pin_desc` entries created by `MA35_PIN()`. Each descriptor names a pin such as `PA0`, carries its global pin number, MFP register offset, field shift, and a list of supported mux names and mux values.
- `MA35_MUX()` entries: per-pin mux alternatives such as GPIO names, UART, NAND, EBI, EPWM, I2C, CAN, SPI, I2S, ADC/EADC, SD/eMMC, Ethernet, timer, smart-card, capture, and keypad functions.
- `ma35d1_get_pin_num()`: converts an MFP register offset and field shift into a global pin number with `(offset - 0x80) * 2 + shift / 4`.
- `ma35d1_pinctrl_info`: `struct ma35_pinctrl_soc_info` pointing to the MA35D1 pin table and conversion callback.
- `ma35_pinctrl_pm_ops`: noirq PM ops using common MA35 suspend/resume functions.
- `ma35d1_pinctrl_probe()`: calls `ma35_pinctrl_probe(pdev, &ma35d1_pinctrl_info)`.
- `ma35d1_pinctrl_of_match`: OF match table with compatible `nuvoton,ma35d1-pinctrl`.
- `ma35d1_pinctrl_driver`: platform driver registered by `ma35d1_pinctrl_init()`.

## Control Flow
During early platform-driver registration, `arch_initcall(ma35d1_pinctrl_init)` registers the MA35D1 driver. When a matching device-tree node is found, probe delegates immediately to the common MA35 probe path with `ma35d1_pinctrl_info`.

The common driver uses `ma35d1_pins` to publish pin names and counts, and uses `ma35d1_get_pin_num()` while parsing `nuvoton,pins` triples into group pin arrays. Mux register writes are later performed by the common driver using offsets, shifts, and mux values from parsed DT state rather than by this file directly.

Suspend and resume callbacks are provided through `DEFINE_NOIRQ_DEV_PM_OPS()` and force pinctrl sleep/default states via the common MA35 helpers.

## Dependencies
- Includes platform driver, module, init, IO, PM, and pinctrl headers.
- Depends on `pinctrl-ma35.h` for `MA35_PIN`, `MA35_MUX`, `struct ma35_pinctrl_soc_info`, and common function declarations.
- Requires `CONFIG_PINCTRL_MA35D1` for this object and `CONFIG_PINCTRL_MA35` for the common implementation.
- Runtime depends on a device-tree node with compatible `nuvoton,ma35d1-pinctrl` and resources/properties expected by `pinctrl-ma35.c`.

## Integration Points
- Build integration comes from `obj-$(CONFIG_PINCTRL_MA35D1) += pinctrl-ma35d1.o`.
- Probe integration is one-way into the common MA35 driver through `ma35_pinctrl_probe()`.
- Power-management integration uses common MA35 suspend/resume through noirq PM ops.
- Device-tree integration uses pin numbers and names from this table together with function/group child nodes parsed by the common driver.

## Risks
- The pin table is large and hand-authored. MFP offsets, shifts, mux values, or mux names must exactly match MA35D1 hardware documentation.
- `ma35d1_get_pin_num()` assumes a uniform mapping from MFP offsets starting at `0x80` and 4-bit fields to pin numbers. Any irregular pin layout would require special handling.
- Mux descriptions are metadata; the common parser accepts DT-provided mux values, so table mux options do not by themselves validate every DT `nuvoton,pins` value.
- Built-in registration via `arch_initcall()` matches the bool Kconfig option. Converting to module support would require init/exit review.

## Test and Build Signals
- Build signal is successful compilation with `CONFIG_PINCTRL_MA35D1=y`, which should also compile the common `pinctrl-ma35.o`.
- Runtime probe should match `nuvoton,ma35d1-pinctrl` and publish 224 pin descriptors.
- Pinmux tests should select representative pins from multiple banks and verify the computed global pin number matches the intended `PA*` through `PN*` descriptor.
- Hardware validation should cover peripherals with dense mux alternatives, because these are most exposed to table-entry errors.
- Suspend/resume testing should confirm noirq PM callbacks reach common pinctrl sleep/default transitions.
