# Research: sources/linux/include/dt-bindings/pinctrl/mt6779-pinfunc.h

## Purpose
Defines MediaTek MT6779 pin-function constants for pinctrl bindings.

## Important APIs/Data Structures
The file includes `mt65xx.h` and enumerates `PINMUX_GPIO<n>__FUNC_*` macros, packing each MT6779 GPIO number with alternate functions for SPI, I2S/TDM/PCM audio, modem hot-plug, touch-panel AO GPIO, PTA, I2C, DMIC, DVFS, and many other SoC functions.

## Control Flow
DTS pinmux states reference these macros; the MediaTek pinctrl driver unpacks the pin number and function field and applies the MT6779 mux configuration.

## Dependencies
Depends on common MediaTek helpers from `dt-bindings/pinctrl/mt65xx.h` and on MT6779 hardware pin tables.

## Integration Points
Integrated by MT6779 platform DTS pinctrl states for mobile SoC peripherals and GPIO use.

## Risks
The table is broad and many pins offer several valid functions, so selecting the wrong symbolic name can pass compilation while routing a signal to the wrong peripheral. Direction suffixes in names are advisory, not a substitute for board-level signal checks.

## Test/Build Signals
Signals include dtc preprocessing, MediaTek pinctrl probe, and runtime peripheral bring-up through the selected MT6779 pins.
