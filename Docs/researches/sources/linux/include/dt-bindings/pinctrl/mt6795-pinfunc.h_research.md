# Research: sources/linux/include/dt-bindings/pinctrl/mt6795-pinfunc.h

## Purpose

This header is the device-tree pin-function binding table for the MediaTek MT6795 pin controller. It gives DTS authors symbolic constants for selecting alternate functions on GPIO pins 0 through 196. The file is data-only: it contains preprocessor definitions that combine a physical pin number with a mux function selector, allowing device-tree `pinmux` properties to refer to named functions instead of raw integer encodings.

## Important APIs/Data Structures

The exported interface is the set of `PINMUX_GPIO<n>__FUNC_<name>` macros. Each macro has the form `(MTK_PIN_NO(<pin>) | <function>)`, where `MTK_PIN_NO` comes from the shared MediaTek pinctrl binding header and the low function value is the mux mode for that pin. Function value `0` is consistently the GPIO mode for the pin, while nonzero values name SoC-specific alternate functions.

The file has 699 `#define` entries over 197 unique pins. The naming convention does not include the SoC name in each macro, unlike some neighboring MediaTek headers; it uses a generic `PINMUX_GPIO...` prefix guarded by `__DTS_MT6795_PINFUNC_H`.

Major function groups represented here include I2S and audio pins, PCM/MRG pins, SPI, I2C `SDA`/`SCL`, UART `UTXD`/`URXD` pairs, SIM interfaces, MSDC card signals, display PWM and DSI tearing-effect pins, camera/master clock signals, BPI bus lines, JTAG/debug functions, USB ID/VBUS, RTC and sleep-clock controls, and watchdog functions.

## Control Flow

There is no runtime control flow. During preprocessing, a DTS or C source that includes this header can expand a symbolic macro into the encoded integer expected by the MediaTek pinctrl binding. The logical flow is:

1. The include guard prevents repeated definitions.
2. `dt-bindings/pinctrl/mt65xx.h` provides `MTK_PIN_NO`.
3. Each `PINMUX_GPIO...` macro encodes one pin/function choice.
4. The device-tree compiler consumes the expanded numeric values wherever the DTS references these macros.

## Dependencies

The only direct dependency is `<dt-bindings/pinctrl/mt65xx.h>`. This dependency is important because the header does not define `MTK_PIN_NO` itself. The macro values also implicitly depend on the MT6795 pin controller driver and binding schema agreeing that the pin-number encoding and function selector bits match the hardware mux tables.

The file uses only C preprocessor syntax, so it does not depend on kernel runtime headers, types, or functions.

## Integration Points

The primary integration point is MT6795 device-tree source. Board DTS files include or indirectly include this binding header and use constants such as `PINMUX_GPIO45__FUNC_SDA0` or `PINMUX_GPIO23__FUNC_MSDC3_DAT0` in pinctrl states. Those pinctrl states are then consumed by the MediaTek pinctrl driver to program hardware mux registers.

The header also integrates with dt-binding validation indirectly: schema examples and board files can reference these names, and the device-tree compiler verifies that the macros are defined at preprocessing time. Consumers must include the correct SoC-specific header to avoid selecting a symbol from an incompatible pin map.

## Risks

The main risk is silent hardware misconfiguration if a macro maps a pin to the wrong mux value. These constants are just integer encodings, so most mistakes still compile and fail later as broken peripherals, wrong signal routing, or unusable boot pins.

The generic `PINMUX_GPIO...` prefix increases collision risk if multiple SoC pinfunc headers are included in the same preprocessing scope. The include guard prevents duplicate inclusion of this file, but it does not prevent name collisions with another header using the same macro prefix.

Function selector gaps are normal for hardware mux tables, but they make manual auditing harder. Reviewers need to preserve the exact numeric selector values rather than renumbering for visual consistency.

## Test/Build Signals

Useful build signals are device-tree compilation of MT6795 boards and preprocessing checks that DTS files can resolve all referenced `PINMUX_GPIO...` macros. Kernel C compilation has limited coverage because the file is macro data and may only be exercised through DT builds.

Stronger validation would compare the 197-pin, 699-definition table against the MT6795 pinctrl driver's expected pin/function table and against hardware documentation. A simple local sanity signal is that every exported pin-function macro expands through `MTK_PIN_NO(<n>) | <mode>` and the observed pin range is GPIO0 through GPIO196.
