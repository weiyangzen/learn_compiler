# Research: sources/linux/include/dt-bindings/pinctrl/mediatek,mt8188-pinfunc.h

## Purpose
Defines MediaTek MT8188 pin-function constants for pinctrl bindings.

## Important APIs/Data Structures
The file includes `mt65xx.h` and then enumerates `PINMUX_GPIO<n>__FUNC_*` macros. Each value combines `MTK_PIN_NO(n)` with a function number for GPIO, touch-panel AO GPIOs, SPI, UART, audio, DMIC, debug monitor, and many SoC-specific alternate functions.

## Control Flow
DTS pinmux entries use these constants directly. The MediaTek pinctrl driver extracts the pin number and function from the packed value and programs MT8188 mux registers.

## Dependencies
Depends on the local MediaTek packing helpers in `mt65xx.h` and on the MT8188 pin/function table.

## Integration Points
Integrated by MT8188 board DTS files and peripheral pin states for audio, debug, storage, serial, camera/control, and GPIO routing.

## Risks
This is a large generated-style table where copy/paste mistakes can select a valid but wrong alternate function. Function names also encode direction hints such as `I`, `O`, or `B`, but electrical compatibility still depends on the pin group.

## Test/Build Signals
Signals include DT preprocessing, MediaTek pinctrl probe, and peripherals appearing on the intended MT8188 GPIO pins with correct alternate functions.
