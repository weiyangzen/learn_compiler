# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32mp257.c

## Purpose

This file describes STM32MP257 pin capabilities and registers a module-capable platform driver for the shared STM32 pinctrl implementation. It provides a package-aware main pin table and a separate Z-bank table for `PZ0` through `PZ9`, covering newer STM32MP25 peripherals and control features such as secure control, I/O synchronization, and RIF control.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32mp257_pins[]`: main STM32MP257 pin table using `STM32_PIN_PKG()` and package masks `STM32MP_PKG_AI`, `STM32MP_PKG_AK`, and `STM32MP_PKG_AL`.
- `static const struct stm32_desc_pin stm32mp257_z_pins[]`: Z-bank table numbered `400` through `409`.
- `STM32_FUNCTION(index, name)`: records selector values and function names for GPIO, low-power timers, SPI/I2S, USART/UART/LPUART, I2C/I3C, SAI, MDF/ADF, Ethernet instances, LCD, DCMI/PSSI/DCMIPP, FMC, FDCAN, OCTOSPIM, PCIe clock request, audio clock, `EVENTOUT`, and `ANALOG`.
- `stm32mp257_match_data` and `stm32mp257_z_match_data`: set `.pins`, `.npins`, `.io_sync_control = true`, `.secure_control = true`, and `.rif_control = true`.
- `stm32mp257_pctrl_match[]`: maps `"st,stm32mp257-pinctrl"` and `"st,stm32mp257-z-pinctrl"` to the corresponding match data and is exported with `MODULE_DEVICE_TABLE(of, ...)`.
- `module_platform_driver(stm32mp257_pinctrl_driver)`: registers the driver through normal module/platform-driver helpers rather than an arch initcall.

## Control Flow

The file has no local muxing algorithm. Loading the built-in or module driver registers `stm32mp257_pinctrl_driver`. Device-tree matching selects main-bank or Z-bank match data, then calls the shared `stm32_pctl_probe`. The common code uses the feature flags to enable SoC-specific handling for I/O synchronization, secure register access, and RIF-controlled pins. Late system sleep callbacks are wired through the common STM32 suspend/resume functions.

## Dependencies

The implementation includes `<linux/module.h>` in addition to Linux init, OF, and platform-device headers because this driver uses module registration and metadata. It depends on `pinctrl-stm32.h` for the STM32 descriptor types, package constants, match-data feature fields, pin/function macros, common probe, and PM callbacks.

## Integration Points

Device trees bind to either `st,stm32mp257-pinctrl` or `st,stm32mp257-z-pinctrl`. Peripheral drivers integrate indirectly through pinctrl states whose function strings and selector numbers must match this file. The `.io_sync_control`, `.secure_control`, and `.rif_control` flags are integration points with the common STM32 driver and platform firmware/security model; they determine whether extra register controls are managed during pin configuration.

## Risks

The table is broad and densely packed, so wrong alternate-function names, function indexes, package masks, or Z-bank numbering can break board pinmux without producing build errors. Feature flags increase the integration risk: a platform with incomplete firmware or incorrect resource descriptions may fail when secure or RIF-controlled registers are touched. Because this file is module-capable, missing module alias coverage would affect auto-loading; `MODULE_DEVICE_TABLE` mitigates that for OF devices.

## Test and Build Signals

Build signals include successful compilation as built-in or module and valid module metadata for `STM32MP257 pinctrl driver`. Runtime signals include OF module autoloading, successful probe for both main and Z-bank compatibles, correct suspend/resume behavior, and board-level validation that requested pin states program secured, RIF-protected, synchronized, and ordinary pins correctly.
