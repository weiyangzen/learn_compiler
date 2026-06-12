# Research: sources/linux/drivers/pinctrl/Kconfig

## Purpose
This file defines the top-level Linux pinctrl configuration menu. It enables the core pin control subsystem, generic pinmux/pinconf helper symbols, many platform-specific pin controller drivers, and sources per-vendor subdirectory Kconfig files.

## Important APIs and Data Structures
The root `menuconfig PINCTRL` gates the whole file. Core helper symbols include `GENERIC_PINCTRL_GROUPS`, `PINMUX`, `GENERIC_PINMUX_FUNCTIONS`, `PINCONF`, `GENERIC_PINCONF`, `GENERIC_PINCTRL`, and `DEBUG_PINCTRL`. Platform symbols include AMD, Apple, AT91, DA850, EIC7700, Ingenic, Rockchip, SCMI, Zynq, ZynqMP, and many others, each expressing dependencies and selected helper frameworks.

## Control Flow
If `PINCTRL` is disabled, none of the nested pinctrl driver options are visible. When enabled, helper capabilities can be selected directly or indirectly by drivers. Individual driver entries constrain visibility using architecture, firmware, bus, MFD, OF, `HAS_IOMEM`, or `COMPILE_TEST` dependencies. At the end, the file sources many subdirectory Kconfigs such as `actions`, `aspeed`, `qcom`, `renesas`, `ti`, and `sunxi`.

## Dependencies
Dependencies are highly driver-specific. Common selected subsystems include `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GPIOLIB`, `GPIOLIB_IRQCHIP`, `REGMAP`, `REGMAP_MMIO`, MFD drivers, firmware APIs, and architecture symbols.

## Integration Points
This file is the configuration entry point that feeds `drivers/pinctrl/Makefile`. Symbols defined here map to object inclusions such as `pinctrl-amd.o`, `pinctrl-zynqmp.o`, and vendor subdirectories. It also exposes compile-test paths so drivers can be built outside their native architecture.

## Risks
Because many drivers select common helper symbols, dependency mistakes can over-enable pinctrl features or miss required GPIO/regmap infrastructure. Long source lists require keeping Kconfig and Makefile subdirectories synchronized. Some entries are bool-only while others are tristate, so module expectations differ per driver.

## Test and Build Signals
Configuration tests should cover `PINCTRL=n`, core-only builds, representative platform drivers, and `COMPILE_TEST` builds. Build signals include the expected helper objects and driver objects appearing from `drivers/pinctrl/Makefile`, plus successful parsing of all sourced vendor Kconfig files.
