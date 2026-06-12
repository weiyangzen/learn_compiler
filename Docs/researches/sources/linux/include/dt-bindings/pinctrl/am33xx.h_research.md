# Research: sources/linux/include/dt-bindings/pinctrl/am33xx.h

## Purpose
Defines AM33xx pinctrl constants, overriding common OMAP pin macros and listing AM335x pad offsets.

## Important APIs/Data Structures
The header includes OMAP pinctrl definitions, redefines pull/input/slew bits for AM33xx, composes standard `PIN_*` active-state macros, removes unsupported off-mode macros, and enumerates AM335x pad offsets from `AM335X_PIN_GPMC_AD0` through USB drive-VBUS pins with min/max bounds.

## Control Flow
DTS pinctrl entries combine a pad offset macro with mode and electrical flags. The AM33xx pinctrl driver decodes the offset and writes padconf register bits.

## Dependencies
Depends on `dt-bindings/pinctrl/omap.h` and AM33xx padconf register layout.

## Integration Points
Integrated by AM335x board DTS pinmux tables for GPMC, LCD, MMC, Ethernet, SPI, UART, I2C, McASP, JTAG, wakeup, PMIC, and USB pins.

## Risks
Because this file undefines and redefines common macros, include order and SoC-specific header choice matter. Using offsets outside min/max or unsupported off-mode flags can misconfigure pads.

## Test/Build Signals
Signals include DT preprocessing, pinctrl state application at probe, and working peripheral pins with expected pull, input, and slew behavior.
