# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8365.h

## Purpose

This header is the MT8365 pin descriptor table for the older MediaTek common pinctrl framework. It declares `mtk_pins_mt8365[]`, a 156-entry `struct mtk_desc_pin` array describing pin numbers, names, SoC ownership string, EINT mappings, and mux alternatives.

## Important APIs/Data Structures

- `mtk_pins_mt8365[]`: static `struct mtk_desc_pin` table consumed by the legacy MediaTek pinctrl common driver.
- `PINCTRL_PIN(number, name)`: generic pinctrl core descriptor embedded in each `MTK_PIN` call.
- `MTK_PIN(...)`: legacy descriptor macro from `pinctrl-mtk-common.h`; differs from the Paris macro by taking a `PINCTRL_PIN()` descriptor, optional pin-specific data, and SoC name string.
- `MTK_EINT_FUNCTION(...)`: EINT mux and line mapping for each pin.
- `MTK_FUNCTION(...)`: mux value/name mapping for GPIO and alternate peripherals.

## Control Flow

The file contains static data only. The MT8365 pinctrl driver includes it in SoC descriptor setup. During probe, the legacy MediaTek common framework registers the pin array with pinctrl, exposes function alternatives, and uses the EINT entries for GPIO interrupt handling. Pin state application from device tree eventually selects one of the listed `MTK_FUNCTION` values for each pin.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>` for `PINCTRL_PIN`.
- Includes `pinctrl-mtk-common.h` for the legacy MediaTek macros and data structures.
- Requires a companion MT8365 driver/source file to define register ranges and wire the array into platform-driver matching.

## Integration Points

- Board DTS pin states select these functions through MediaTek pinctrl bindings.
- The common MediaTek driver reads the pin names and functions for pinctrl group/function registration.
- EINT entries integrate with MediaTek interrupt handling so GPIO pins can be used as interrupt sources.

## Risks

- This file uses the legacy descriptor shape, not `struct mtk_pin_desc` from Paris; mixing frameworks would be a type/API mismatch.
- Pin names include functional labels for some nonstandard pins such as bias, reset, test, and connectivity controls, so treating all entries as ordinary GPIO pads may be misleading.
- EINT data is embedded per pin and must track hardware numbering exactly.
- Missing or wrong alternate functions cause board-level pinmux failures that compile-time checks cannot catch.

## Test/Build Signals

- Build coverage requires compiling the MT8365 pinctrl driver against `pinctrl-mtk-common`.
- Runtime confirmation comes from successful probe, correct pin list in debugfs, and functional DTS pin states for display, SPI, I2S, Ethernet, UART, storage, and connectivity pins.
- GPIO interrupt tests should include pins near the high end of the table where special-purpose names appear.
