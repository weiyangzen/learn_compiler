# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32.h

## Purpose
This header defines the SoC-description contract for the shared STM32 pinctrl core. SoC-specific pin-table files use it to declare pins, supported functions, package masks, and match data, then call the shared probe and PM helpers.

## Important APIs/Data Structures
Pin/function encoding macros include `STM32_PIN_NO(x)`, `STM32_GET_PIN_NO(x)`, `STM32_GET_PIN_FUNC(x)`, `STM32_PIN_GPIO`, `STM32_PIN_AF(x)`, `STM32_PIN_ANALOG`, `STM32_PIN_RSVD`, and `STM32_CONFIG_NUM`.

Package flags such as `STM32MP_PKG_AA`, `AB`, `AC`, `AD`, `AI`, `AK`, and `AL` allow the core to filter pin availability by package. `struct stm32_desc_function` stores a function number and name. `struct stm32_desc_pin` wraps a `pinctrl_pin_desc`, package mask, and function table. `STM32_PIN()`, `STM32_PIN_PKG()`, and `STM32_FUNCTION()` simplify static table declarations.

`struct stm32_pinctrl_match_data` supplies the pin table, pin count, and feature flags for secure control, IO sync, and RIF control. Exported helper prototypes are `stm32_pctl_probe()`, `stm32_pinctrl_suspend()`, and `stm32_pinctrl_resume()`.

## Control Flow
The header has no runtime control flow. It shapes static SoC data that the shared core consumes during `stm32_pctl_probe()`. The core uses match data to allocate available pins, validate requested functions, enable optional security/IO-sync/RIF behaviors, and register pinctrl/GPIO banks.

## Dependencies
The header includes kernel device, pinctrl, platform, and PM types. It assumes SoC files will provide arrays of `struct stm32_desc_pin` compatible with Linux pinctrl descriptors.

## Integration Points
SoC-specific drivers include this header, declare match data, and use `stm32_pctl_probe()` as their platform-driver probe. Their PM callbacks can call the exported suspend/resume helpers. Device-tree pinmux cells are decoded using the macros here.

## Risks
`STM32_CONFIG_NUM` is derived from the reserved function enum, so every pin function table must be sized and ordered consistently. Package masks determine pin availability; wrong masks can hide valid pins or expose unavailable balls. Function encoding uses the low 8 bits for function ID and the high bits for pin number, so callers must not overlap those fields.

## Test/Build Signals
Build signals come from SoC pin-table files compiling with these macros and linking against the exported core helpers. Runtime validation should show package filtering, function validation, and pinmux decoding working for representative GPIO, alternate, analog, and reserved functions.
