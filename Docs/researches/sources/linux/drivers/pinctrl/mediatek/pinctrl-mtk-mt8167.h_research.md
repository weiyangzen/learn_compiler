# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8167.h

## Purpose

This header provides the MT8167 pin descriptor array for the legacy MediaTek common pinctrl driver. It maps PINCTRL pins 0 through 124 to GPIO names, EINT numbers, and alternate mux functions for board-level pin configuration.

## Important APIs/Data Structures

- `mtk_pins_mt8167[]`: static `struct mtk_desc_pin` array containing the complete MT8167 pin list.
- `PINCTRL_PIN(number, name)`: core Linux pinctrl descriptor for each pin.
- `MTK_PIN(...)`: MediaTek descriptor wrapper. The package ball field is `NULL` throughout this file, and the SoC name string is `"mt8167"`.
- `MTK_EINT_FUNCTION(0, n)`: maps each pin to an EINT function with line numbers that track the pin number.
- `MTK_FUNCTION(sel, name)`: defines mux selector values for GPIO and alternate functions such as PWM, DPI, I2S, Ethernet-style external signals, connectivity debug, SQI flash, I2C, UART, MSDC, HDMI, and NAND-style signals.

## Control Flow

The file is declarative only. The descriptor array is included by MT8167 pinctrl support and registered through `pinctrl-mtk-common`. Runtime pinctrl operations use table lookups from `mtk_pins_mt8167[]` to determine valid mux values, then the common driver performs the register writes.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>` for `PINCTRL_PIN`.
- Includes `pinctrl-mtk-common.h` for the MediaTek legacy pinctrl descriptor API.
- Requires the MT8167 pinctrl driver source and common register operation helpers outside this header.

## Integration Points

- Device tree pinctrl states depend on this file's pin labels and function strings.
- GPIO IRQ users depend on the one-to-one EINT mappings represented by `MTK_EINT_FUNCTION(0, n)`.
- Peripheral drivers indirectly integrate through board pinctrl states for DPI display, audio, UART, I2C, MSDC storage, HDMI signals, PWM, and external bus pins.
- Because the package ball field is `NULL`, hardware schematic correlation must come from external documentation rather than this header.

## Risks

- The absence of package ball names reduces the file's usefulness for board-level review and increases reliance on external datasheets.
- Every pin is listed with an EINT mapping; if any pins are not actually IRQ-capable on silicon, IRQ requests may misbehave or fail later in the stack.
- Alternate functions share pins heavily across display, external bus, storage, and debug paths, so a single wrong mux selector can break multiple board functions.
- Selector naming follows legacy conventions such as bracketed debug names, which can be easy to mistype in device tree data.

## Test/Build Signals

- Compile MT8167 pinctrl support to catch descriptor and macro compatibility issues.
- Device tree build/boot logs should be reviewed for invalid pin names or functions.
- Runtime smoke tests should exercise GPIO direction/value, EINT delivery, and representative muxed peripherals such as I2C, UART, MSDC0, and display/HDMI pins.
- Strong failure signals include pinctrl state application errors, missing IRQs, display pinmux failures, or storage probe failures.
