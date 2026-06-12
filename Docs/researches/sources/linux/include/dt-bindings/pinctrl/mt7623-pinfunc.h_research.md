# Research: sources/linux/include/dt-bindings/pinctrl/mt7623-pinfunc.h

## Purpose

This header provides MediaTek MT7623 device-tree pin-function constants. It maps named SoC pad functions to encoded pinmux values so DTS pinctrl states can select hardware alternate functions without embedding raw integers.

## Important APIs/Data Structures

The exported API is the set of `MT7623_PIN_<n>_<pad>_FUNC_<function>` macros. Each macro expands to `(MTK_PIN_NO(<pin>) | <function>)`. The macro name includes the pin number, the primary pad/signal name, and the selected function, which makes it more descriptive than headers that only use `GPIO<n>`.

The file contains 492 `#define` entries for 153 unique pins. The represented pin numbers are sparse, ranging from GPIO0 through GPIO278. That sparsity is intentional in the table shape: not every numeric pin in the range has definitions in this header.

The functions cover power-wrapper SPI pins, SPI0/SPI1, RTC/watchdog/sleep-clock controls, UART flow control and data pins, PCM/MRG, external interrupts, PCIe reset/wake/clock-request signals, keypad rows and columns, connectivity MCU and DSP debug pins, I2S, NAND, infrared, I2C, MSDC, Ethernet `G2` signals, MDIO/MDC, test modem pins, antenna select, PWM, SPDIF/ADC alternates, and JTAG reset.

## Control Flow

There is no runtime behavior. The compile-time flow is:

1. `__DTS_MT7623_PINFUNC_H` guards the header against repeated inclusion.
2. `<dt-bindings/pinctrl/mt65xx.h>` supplies `MTK_PIN_NO`.
3. Preprocessor macros encode pin number and mux selector values.
4. DTS compilation resolves the named constants into numeric pinmux entries.

Definitions are grouped by physical pin, and each group lists GPIO mode first followed by alternate mux functions. Some pins expose bidirectional or swapped alternatives, such as SPI input/output inversions or PCM/MRG transmit/receive alternatives.

## Dependencies

The direct dependency is the shared MediaTek dt-binding header `dt-bindings/pinctrl/mt65xx.h`. The encoded values must match the MT7623 pinctrl driver's interpretation of `MTK_PIN_NO` and mux mode bits. They also depend on the SoC hardware pinout and vendor mux tables being represented accurately.

No kernel types, functions, or runtime symbols are used; the file is pure preprocessor data.

## Integration Points

MT7623 DTS files consume these macros in pinctrl state nodes for storage, networking, PCIe, audio, serial, I2C, SPI, NAND, and board-management functions. The MediaTek pinctrl driver receives the encoded values from device tree and programs the corresponding mux registers.

The descriptive macro naming is an integration aid for board authors because it exposes both the physical pad label and the requested function. It also means consumers are tied to the exact spelling of these public binding constants.

## Risks

Sparse pin coverage raises an auditing risk: missing intermediate pin numbers may be valid if the SoC has holes or unlisted pads, but they can also hide accidental omissions. Review should distinguish intentional gaps from missing definitions.

Several functions have similar names across pins, especially PCIe control lines, connectivity debug pins, and swapped SPI/PCM alternatives. Copy/paste errors in pin numbers or selector values can compile cleanly while routing a signal incorrectly.

Because DTS files rely on macro names as binding ABI, changing names or removing aliases can break external board descriptions even if the numeric encoding remains unchanged.

## Test/Build Signals

Successful DTB compilation for MT7623 boards verifies that referenced macros exist and that the include path provides `mt65xx.h`. Static checks can confirm 492 definitions, 153 unique pins, and expansion through `(MTK_PIN_NO(n) | mode)`.

Functional validation requires boot or hardware tests for the affected peripherals, especially PCIe, Ethernet, storage, and serial buses, because the device-tree compiler cannot prove that a mux selector corresponds to the intended physical signal.
