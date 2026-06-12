# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8127.h

## Purpose

This header defines the MT8127 pin list for the older MediaTek common pinctrl framework. It maps each SoC pin to a kernel pin number, package ball name, EINT mapping, and available alternate functions. The table covers PINCTRL pins 0 through 142.

## Important APIs/Data Structures

- `mtk_pins_mt8127[]`: static `struct mtk_desc_pin` array used by the legacy `pinctrl-mtk-common` implementation.
- `PINCTRL_PIN(number, name)`: Linux pinctrl-core pin descriptor embedded in every `MTK_PIN` entry.
- `MTK_PIN(...)`: MediaTek wrapper that attaches package ball information, SoC name string `"mt8127"`, EINT data, and mux functions to each pin.
- `MTK_EINT_FUNCTION(...)`: gives EINT support information. Several pins use `NO_EINT_SUPPORT`, while named EINT pins map to explicit interrupt lines.
- `MTK_FUNCTION(sel, name)`: maps mux selector values to functions such as power wrap SPI, audio, UART, DPI, external memory, MSDC, HDMI, keypad, I2C, and debug monitor signals.

## Control Flow

This header has no direct control flow. The common MTK pinctrl driver reads the static descriptor table during SoC registration. Later, when a device tree pinctrl state is selected, the common driver matches requested pin/function data against `mtk_pins_mt8127[]` and programs the SoC pinmux registers through the common layer.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>` for `PINCTRL_PIN`.
- Includes `pinctrl-mtk-common.h` for `struct mtk_desc_pin`, `MTK_PIN`, `MTK_FUNCTION`, `MTK_EINT_FUNCTION`, and `NO_EINT_SUPPORT`.
- Depends on the MT8127 pinctrl driver source to reference this table and provide register ranges and SoC-level operations.

## Integration Points

- Device tree pinctrl nodes for MT8127 boards consume the pin numbers and function names in this table.
- GPIO and IRQ consumers depend on correct EINT metadata, especially for pins named `EINT0` through `EINT21`.
- Peripheral drivers for HDMI, MSDC, UART, I2C, DPI display, NAND/external memory, and audio rely on board pinctrl states that resolve through these descriptors.
- Package ball strings such as `"P22"` and `"AE21"` are useful for hardware bring-up and schematic correlation.

## Risks

- Some pins do not support EINT, and this is represented explicitly with `NO_EINT_SUPPORT`; requesting IRQs on those pins should fail.
- Alternate function names encode older SoC naming conventions such as bracketed debug names and bus-signal names; inconsistencies with device tree bindings can cause lookup failures.
- The table is purely declarative, so compile success does not prove electrical correctness, package ball accuracy, or valid mux selection for a board design.
- MT8127 has several overlapping functional domains on the same pins, including display, external bus, keypad, and connectivity debug signals. Incorrect mux selection can affect unrelated subsystems.

## Test/Build Signals

- Build the MT8127 pinctrl driver path with `pinctrl-mtk-common.h` users enabled to catch macro or descriptor layout errors.
- Device tree build and boot logs should be inspected for invalid pin/function references.
- Runtime validation should include GPIO control, EINT handling on supported EINT pins, and one or more muxed peripherals such as UART, I2C, MSDC, and HDMI/CEC pins.
- Failures usually appear as pinctrl state selection errors, IRQ request failures on non-EINT pins, or peripherals probing but receiving no external signal.
