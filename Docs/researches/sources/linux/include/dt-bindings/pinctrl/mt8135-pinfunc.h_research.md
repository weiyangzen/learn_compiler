# Research: sources/linux/include/dt-bindings/pinctrl/mt8135-pinfunc.h

## Purpose

This header is the MT8135 pin-function binding table for MediaTek pinctrl device-tree users. It exposes symbolic constants that encode each supported pin/function selection, allowing MT8135 DTS files to describe pin muxing without raw numeric pinmux values.

## Important APIs/Data Structures

The exported symbols are `MT8135_PIN_<n>_<pad>__FUNC_<function>` macros. Each macro expands to `(MTK_PIN_NO(<pin>) | <function>)`. The macro names include the SoC, pin number, pad name, and alternate function name. GPIO mode is represented by selector `0`, and alternate functions use nonzero selector values.

The file has 1080 `#define` entries for 203 unique pins, covering GPIO0 through GPIO202. The table is dense by pin number and lists multiple alternate modes for many pads.

Function groups include MSDC0 and MSDC3 storage pins, NAND control/data pins, external interrupt aliases, I2S/audio DAC/PCM signals, SPI1, USB test and VBUS signals, camera clocks and camera data pins, PWM, display/DSI/DPI-related signals, keypad rows/columns, I2C buses, UART ports, IRDA, test outputs, clock outputs, touchscreen auxiliary signals, and manufacturing/test clock functions.

## Control Flow

There is no executable control flow. The compile-time flow is:

1. `__DTS_MT8135_PINFUNC_H` prevents duplicate inclusion.
2. `<dt-bindings/pinctrl/mt65xx.h>` is included to provide `MTK_PIN_NO`.
3. The preprocessor defines one constant per valid pin/function pairing.
4. MT8135 device-tree source expands these constants during DTB compilation.
5. The MediaTek pinctrl driver interprets the resulting encoded values when applying pinctrl states.

Definitions are ordered by increasing pin number and grouped so the alternatives for a pad are visible together.

## Dependencies

The direct dependency is `dt-bindings/pinctrl/mt65xx.h`. Correctness depends on the shared `MTK_PIN_NO` encoding and on the MT8135 pinctrl driver using the same pin numbers and mux selector values as this binding header.

The header is pure macro data and does not depend on runtime kernel symbols. Its practical consumers are DTS files and the device-tree preprocessing/build pipeline.

## Integration Points

MT8135 board and SoC DTS files use these constants inside pinctrl state definitions for storage, display, audio, camera, serial, USB, and low-speed peripheral pins. The file is part of the dt-bindings ABI: external DTS users can include it and expect stable names and values.

The MT8135 pinctrl driver is the runtime endpoint for the encoded values. It receives the selected pinmux entries from the flattened device tree and programs the SoC mux registers accordingly.

## Risks

The large table has high copy/paste risk. Many pins share similar alternate functions, especially MSDC/NAND, EINT, audio, camera, and test signals. A wrong pin number or selector value can pass compilation but break the target peripheral.

Some alternate functions are board- or manufacturing-oriented, such as USB test signals, test outputs, and manufacturing clock pins. Accidentally selecting those instead of the intended peripheral can be difficult to diagnose from software logs.

Renaming macros is compatibility-sensitive because DTS files treat these binding names as source-level ABI. Removing or changing a name can break downstream board trees even if the underlying hardware encoding is unchanged.

## Test/Build Signals

DTB builds for MT8135 platforms provide the basic signal that the header parses and that referenced macros are present. Static sanity checks can confirm 1080 macro definitions, GPIO0 through GPIO202 coverage, and consistent `(MTK_PIN_NO(n) | mode)` encoding.

Hardware or driver-level validation is needed to catch incorrect selector values. Relevant test coverage should include the peripherals whose pinctrl states use this file, especially boot-critical storage, console UART, display, camera, I2C, and audio pins.
