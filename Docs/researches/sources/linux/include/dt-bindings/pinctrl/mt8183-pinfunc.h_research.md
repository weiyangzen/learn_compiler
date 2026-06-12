# Research: sources/linux/include/dt-bindings/pinctrl/mt8183-pinfunc.h

## Purpose

This header is the MediaTek MT8183 device-tree pin function binding table. It gives DTS authors symbolic constants for selecting GPIO and alternate functions on MT8183 pins, using one macro per legal pin/function mux setting.

The file is declarative only. It contains no executable C logic; its behavior comes from preprocessor constants consumed by device-tree sources and the MediaTek pinctrl binding stack.

## Important APIs/Data Structures

- Include guard: `__MT8183_PINFUNC_H`.
- Dependency include: `<dt-bindings/pinctrl/mt65xx.h>`.
- Core macro shape: `PINMUX_GPIO<n>__FUNC_<function> (MTK_PIN_NO(<n>) | <mode>)`.
- Pin coverage: GPIO0 through GPIO179.
- Macro inventory: 927 `PINMUX_` constants: 180 mode-0 GPIO selections and 747 alternate-function selections.
- Mode slots: mode 0 is GPIO; alternate modes use numeric mux values 1 through 7, with sparse availability per pin.
- Major function families visible in the table include debug monitor outputs, antenna selection, I2C `SCL`/`SDA`, PWM, I2S audio, DBPI display, connectivity/JTAG, SCP/SSPM/JTAG, MSDC, UART, PCM, TDM, PWRAP SPI, and modem signals.

## Control Flow

There is no runtime control flow. The only compile-time flow is the include guard followed by macro definitions. Consumers select one of these constants in DTS pin configuration data; the encoded value combines the pin number from `MTK_PIN_NO()` with the mux mode using bitwise OR.

## Dependencies

The file depends on `dt-bindings/pinctrl/mt65xx.h` for `MTK_PIN_NO()`. It also depends on the MediaTek pinctrl binding convention that the low mux mode bits can be ORed into the encoded pin number.

No local structs, enums, functions, or external driver symbols are declared here.

## Integration Points

This header integrates with MT8183 device-tree files that include pin function constants for `pinmux` properties. It must match the SoC-specific pinctrl driver and hardware mux tables for MT8183 so that symbolic DTS selections map to the intended register mode values.

The constants are also part of the dt-bindings ABI. Renaming or changing numeric encodings can break existing DTS files even though the header itself has no compiled control logic.

## Risks

- Numeric mode mistakes are high impact because `MTK_PIN_NO(n) | mode` directly determines hardware mux selection.
- Sparse mode slots mean consumers cannot infer that every pin supports every function or mode 1-7.
- Function names are repeated across different pins and modes; selecting the wrong suffixed function can silently route a peripheral to the wrong pad.
- The closing comment uses `__MT8183-PINFUNC_H` while the guard is `__MT8183_PINFUNC_H`; this is cosmetic but can confuse manual review.
- Because this is a binding header, churn in symbol names is an ABI risk for DTS users.

## Test/Build Signals

Useful validation signals are C preprocessing of DTS files that include this header, dt-binding/device-tree build checks for MT8183 boards, and compiler errors for missing `MTK_PIN_NO()` or undefined `PINMUX_` names. Runtime confidence comes from board-level pinctrl probing and peripheral bring-up for functions such as I2C, SPI, I2S, MSDC, UART, and display pins.
