# Research: sources/linux/drivers/pinctrl/sprd/pinctrl-sprd.h

## Purpose
This header defines the compact pin metadata format and public entry points for Spreadtrum pinctrl SoC wrapper drivers.

## Important APIs/Data Structures
`SPRD_PIN_INFO(num, type, offset, width, reg)` packs a pin number, `enum pin_type`, bit offset, bit width, and register index into one integer. The companion macros `SPRD_PINCTRL_PIN()` and `SPRD_PINCTRL_PIN_DATA()` unpack that encoded value into `struct sprd_pins_info`.

`enum pin_type` distinguishes `GLOBAL_CTRL_PIN`, `COMMON_PIN`, and `MISC_PIN`. `struct sprd_pins_info` is the SoC-facing descriptor consumed by the core. It carries the pin name, pin number, type, and global-control bitfield metadata.

The exported function declarations are `sprd_pinctrl_core_probe()`, `sprd_pinctrl_remove()`, and `sprd_pinctrl_shutdown()`.

## Control Flow
The header itself has no runtime flow. It shapes compile-time data construction: an SoC file defines encoded enum constants, builds a `struct sprd_pins_info[]` with `SPRD_PINCTRL_PIN()`, and passes the array to `sprd_pinctrl_core_probe()`.

## Dependencies
Only `struct platform_device` is forward-declared, keeping the header lightweight. The bit packing depends on each field staying within the allocated masks: 12 bits for pin number, 4 for type, 8 for offset, 4 for width, and 4 for register index.

## Integration Points
This file is the contract between SC9860-style SoC tables and `pinctrl-sprd.c`. It also provides the remove and shutdown helpers used directly as platform-driver callbacks.

## Risks
The packing macros truncate silently if callers exceed field widths. Because register indices for global-control pins are only 4 bits, future SoCs with more than 16 encoded global register slots would need a format change. The macro-generated name defaults to the enum token string; changing enum names changes DT-visible pin names if board files use those strings.

## Test/Build Signals
Build signals are successful compilation of a SoC wrapper using `SPRD_PINCTRL_PIN()` and successful linkage against the exported core helpers. Runtime validation belongs in the consumer driver: pin names must resolve from DT, and decoded numbers/types must lead to correct MMIO addresses in the core.
