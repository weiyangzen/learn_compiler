# Research: sources/linux/include/dt-bindings/pinctrl/mt6797-pinfunc.h

## Purpose

This header defines the device-tree pin-function constants for the MediaTek MT6797 pin controller. It lets MT6797 DTS files specify pin mux settings with symbolic names rather than raw numeric values. The content is a static SoC mux map for GPIO0 through GPIO261.

## Important APIs/Data Structures

The public API is the set of `MT6797_GPIO<n>__FUNC_<name>` macros. Each macro expands to `(MTK_PIN_NO(<pin>) | <function>)`. The `MTK_PIN_NO` portion encodes the pin number using the shared MediaTek binding convention, and the small integer after the bitwise OR is the hardware mux selector for that pin.

The file contains 1092 `#define` entries covering 262 unique pins. Function selector `0` is used for GPIO mode; selectors `1` through `7` describe alternate functions where available. The naming scheme includes the SoC prefix `MT6797_`, which helps avoid accidental conflicts with other MediaTek pinfunc binding headers.

The table covers camera CSI lanes at the beginning of the pin range, display DPI pins, SPI buses, I2C variants, PCM/I2S audio, UART/modem pins, PWM, antenna-select signals, MSDC/card signals, SIM/UIM hot-plug and data pins, C2K modem debug signals, SCP and connectivity MCU JTAG/AICE, DFD, ANC, and LTE JTAG/debug functions.

## Control Flow

This file has no executable control flow. Its compile-time flow is:

1. The include guard `__DTS_MT6797_PINFUNC_H` prevents multiple inclusion.
2. The shared `dt-bindings/pinctrl/mt65xx.h` header is included for `MTK_PIN_NO`.
3. The preprocessor exposes one macro per supported pin/function pairing.
4. Device-tree compilation expands referenced macros into integer pinmux values consumed by the MT6797 pinctrl driver.

The order of definitions follows ascending GPIO numbers, grouping all known mux choices for a pin together. That organization is the primary way humans audit the table.

## Dependencies

The only direct textual dependency is `<dt-bindings/pinctrl/mt65xx.h>`. Correct behavior also depends on agreement with MT6797 hardware mux register definitions and the kernel pinctrl driver for this SoC. The header itself does not include runtime driver code or define register layouts.

Because this is a dt-binding header, DTS preprocessing support is also an integration dependency: board descriptions must be compiled in an environment where Linux dt-bindings include paths are available.

## Integration Points

MT6797 board and SoC device-tree files use these macros in pinctrl state definitions. Peripherals such as camera, display, SPI, I2C, audio, modem, storage, and debug blocks select pins by referencing these constants in `pinmux` arrays. The resulting numeric values are interpreted by the MediaTek pinctrl binding and driver.

The file also serves as a stable naming contract for out-of-tree DTS files. Renaming a macro, even without changing the numeric value, can break device-tree sources that include this header.

## Risks

Incorrect mux selector values are the highest risk because the device-tree compiler generally cannot detect that a valid integer routes the wrong hardware signal. A wrong value may present as a peripheral timeout, swapped bus lane, unavailable debug port, or a board-specific boot failure.

The table includes many debug and modem-related aliases with selector values up to `7`. These are easy to confuse because similar JTAG/AICE/DFD/C2K names appear on multiple pins. Care is needed when editing or reviewing repeated signal groups.

The header has broad pin coverage and many macro names; duplicate names, copy/paste pin-number mistakes, or inconsistent suffixes would affect DTS consumers at compile time or hardware bring-up time. Since this is a public binding, compatibility risk applies to downstream DTS users.

## Test/Build Signals

The strongest routine signal is successful DTB builds for MT6797 platforms that include this header and instantiate pinctrl states. Preprocessor failures catch missing or renamed macros, but not wrong numeric mux selectors.

A useful static signal is that the file has 1092 macro definitions over GPIO0 through GPIO261 and each functional macro follows the `(MTK_PIN_NO(n) | mode)` encoding pattern. Deeper validation requires comparing the constants against the MT6797 pinctrl driver's mux table or vendor hardware documentation.
