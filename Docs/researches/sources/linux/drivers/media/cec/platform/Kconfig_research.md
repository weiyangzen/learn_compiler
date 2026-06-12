# Research: sources/linux/drivers/media/cec/platform/Kconfig

## Purpose
This Kconfig file defines platform CEC controller drivers for embedded controllers, SoCs, GPIO bit-banging, and board-specific CEC hardware.

## Important APIs/Data Structures
Important symbols include `CEC_CROS_EC`, `CEC_MESON_AO`, `CEC_MESON_G12A_AO`, `CEC_GPIO`, `CEC_SAMSUNG_S5P`, `CEC_STI`, `CEC_STM32`, `CEC_TEGRA`, `CEC_SECO`, and `CEC_SECO_RC`. These select combinations of `CEC_CORE`, `CEC_NOTIFIER`, `CEC_PIN`, `GPIOLIB`, regmap, and platform-specific dependencies.

## Control Flow
When sourced by the CEC support menu, each platform driver option becomes visible if its architecture, bus, or compile-test dependencies are met. Selected symbols feed `drivers/media/cec/platform/Makefile` and child driver Makefiles.

## Dependencies
Dependencies include `CROS_EC`, `ARCH_MESON`, `COMMON_CLK`, `OF`, `PREEMPTION`, `GPIOLIB`, SoC architecture symbols, `PCI`, `DMI`, `HAS_IOPORT`, and RC core constraints for SECO IR support.

## Integration Points
This file selects shared CEC framework capabilities required by each platform driver. `CEC_GPIO` is notable because it selects `CEC_PIN` and `CEC_NOTIFIER`, binding the generic GPIO driver to the software pin engine.

## Risks
Incorrect selects can produce unresolved symbols in child drivers, especially for notifier and pin APIs. Architecture and compile-test conditions must balance build coverage against impossible hardware dependencies. GPIO CEC requires preemption or compile-test because its timing-sensitive bit-banged implementation relies on predictable scheduling.

## Test/Build Signals
Signals include menu visibility under appropriate architecture/compile-test settings and successful builds for each selected platform symbol. Cross-builds with `COMPILE_TEST` are especially useful for Meson, S5P, STI, STM32, Tegra, GPIO, and SECO coverage.
