# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32mp157.c

## Purpose

This file supplies STM32MP157 pin metadata for the shared STM32 pinctrl subsystem. It contains a package-aware main pin table for ports `A` through `K` and a separate `Z`-bank table for pins `PZ0` through `PZ7`. The data lets the common STM32 driver expose the correct mux functions for `"st,stm32mp157-pinctrl"` and `"st,stm32mp157-z-pinctrl"` device-tree nodes.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32mp157_pins[]`: main STM32MP157 pin table. Entries use `STM32_PIN_PKG()` to attach package masks such as `STM32MP_PKG_AA`, `STM32MP_PKG_AB`, `STM32MP_PKG_AC`, and `STM32MP_PKG_AD`.
- `static const struct stm32_desc_pin stm32mp157_z_pins[]`: separate pin table for the Z GPIO bank, numbered `400` through `407`.
- `STM32_FUNCTION(index, name)`: lists alternate-function selector values for GPIO, timers, USART/UART, SPI/I2S, I2C, SAI, SDMMC, QSPI, Ethernet, MDIOS, FDCAN, DCMI, LCD, FMC, USB SOF, HDP, `EVENTOUT`, and `ANALOG`.
- `stm32mp157_match_data` and `stm32mp157_z_match_data`: pass each table and pin count to the shared STM32 probe.
- `stm32mp157_pctrl_match[]`: maps `"st,stm32mp157-pinctrl"` and `"st,stm32mp157-z-pinctrl"` to the appropriate match-data object.

## Control Flow

The file is data-driven. `arch_initcall(stm32mp157_pinctrl_init)` registers a platform driver named `stm32mp157-pinctrl`. The OF match table chooses either the main or Z-bank `stm32_pinctrl_match_data`, and the shared `stm32_pctl_probe` routine performs actual pinctrl registration. Suspend and resume are delegated to common STM32 callbacks through `SET_LATE_SYSTEM_SLEEP_PM_OPS`.

## Dependencies

The source includes Linux init, OF, and platform-device headers, plus `pinctrl-stm32.h` for STM32 pin descriptors, package constants, match data, macros, probe, and PM helpers. It assumes the common STM32 pinctrl implementation understands package masks in `STM32_PIN_PKG()` entries and can operate on a separate Z-bank controller instance.

## Integration Points

Board device trees integrate with this file by using either `st,stm32mp157-pinctrl` for the main controller or `st,stm32mp157-z-pinctrl` for the Z bank. Peripheral pin states depend on the string names and selector values recorded here. The Z-bank split is an important integration boundary because it maps to a distinct compatible and uses high pin numbers rather than a continuation of the main GPIO range.

## Risks

The highest risk is table drift from the reference manual: wrong package masks may expose unavailable pins, while wrong function indexes can program an alternate function that does not match the requested peripheral. Because the same platform driver handles both main and Z-bank compatibles, match-data mistakes can cause a valid node to register the wrong pin set. Unlike newer STM32MP257 data, this file does not set secure, I/O sync, or RIF feature flags in match data, so any such requirement would have to be handled by the common driver or another SoC revision.

## Test and Build Signals

Useful build signals are successful compilation of the STM32 pinctrl driver and absence of unresolved common STM32 symbols. Runtime signals include successful probe for both compatible strings, correct pin/function visibility in debugfs, package filtering that matches the board package, and peripheral-level validation for SDMMC, Ethernet, display, camera, serial, and Z-bank low-power pins.
