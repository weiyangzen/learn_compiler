# Research: sources/linux/include/dt-bindings/pinctrl/mt8186-pinfunc.h

## Purpose

This header defines the MediaTek MT8186 device-tree pin function constants. It lets DTS pinctrl nodes select MT8186 GPIO pins and alternate mux functions through stable symbolic names instead of raw pin/mode numbers.

The content is a generated-style binding inventory, not implementation code. It encodes the valid mux choices exposed for the SoC.

## Important APIs/Data Structures

- Include guard: `__MT8186_PINFUNC_H`.
- Dependency include: `"mt65xx.h"`.
- Core macro shape: `PINMUX_GPIO<n>__FUNC_<function> (MTK_PIN_NO(<n>) | <mode>)`.
- Pin coverage: GPIO0 through GPIO184.
- Macro inventory: 976 `PINMUX_` constants: 185 mode-0 GPIO selections and 791 alternate-function selections.
- Mode slots: mux values range from 0 through 7; mode 0 is always the GPIO function, while alternate modes are sparse.
- Prominent function families include debug monitor signals, SCP interfaces, I2S audio, PWM, DPI display, antenna selection, CLKM outputs, UART, TDM receive, SPINOR, SPM/SSPM/SCP/ADSP JTAG, MSDC, I2C `SCL`/`SDA`, LVTS, and connectivity signals.

## Control Flow

There is no executable control flow. Preprocessor inclusion is guarded, then macro constants are made available to device-tree sources. Each constant encodes a pin identifier from `MTK_PIN_NO()` plus the hardware mux mode value.

## Dependencies

The only direct header dependency is `mt65xx.h`, which provides `MTK_PIN_NO()`. The path style is a quoted include, unlike the MT8183 header's angle-bracket include, so it relies on the local dt-bindings include search path.

Semantically, it depends on MT8186 pinctrl driver tables and the SoC hardware mux numbering using the same pin and mode values.

## Integration Points

MT8186 DTS and DTSI files use these constants in pinctrl `pinmux` properties. The MediaTek pinctrl driver decodes the same encoded values to program mux registers for peripherals such as audio, display, storage, serial buses, debug, and connectivity blocks.

The header is part of the device-tree ABI. Existing board descriptions may depend on exact macro names and values.

## Risks

- Any mismatch between a `PINMUX_GPIO...` macro and the actual hardware mux value will produce valid-looking DTS that configures the wrong pad mode.
- Alternate-function slots are intentionally sparse; missing mode numbers do not imply an error.
- Many debug, SCP, ADSP, and connectivity functions are visually similar, making copy/paste mistakes likely.
- Include path style differs from MT8183; moving this file without preserving include search behavior can break preprocessing.
- Symbol renames or value changes can break downstream DTS users even if C compilation still succeeds.

## Test/Build Signals

Build signals include successful preprocessing and compilation of MT8186 device trees that include this header, absence of undefined `PINMUX_` symbols, and dtc/dt-schema checks for pinctrl nodes. Functional signals come from MT8186 board boot tests where pinctrl applies states and peripherals such as DPI, I2S, SPI, I2C, MSDC, UART, SCP, and connectivity interfaces operate on the expected pins.
