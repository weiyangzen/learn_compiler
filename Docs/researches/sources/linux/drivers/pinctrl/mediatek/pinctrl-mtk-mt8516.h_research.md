# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8516.h

## Purpose

This header defines the MT8516 SoC pin table for the legacy MediaTek pinctrl framework. It provides `mtk_pins_mt8516[]`, a 125-entry `struct mtk_desc_pin` array that describes EINT-labeled pins, GPIO aliases, and alternate functions for audio, SPI, I2C, Ethernet, NAND, storage, debug, and connectivity signals.

## Important APIs/Data Structures

- `mtk_pins_mt8516[]`: static SoC pin descriptor array.
- `PINCTRL_PIN(...)`: embeds the generic pinctrl pin number and display name.
- `MTK_PIN(...)`: legacy MediaTek macro from `pinctrl-mtk-common.h` that binds pinctrl, EINT, and mux-function metadata.
- `MTK_EINT_FUNCTION(...)`: maps each pin to its EINT line.
- `MTK_FUNCTION(...)`: maps mux values to function names, with function 0 normally being a GPIO alias.

## Control Flow

There is no runtime logic in this file. The MT8516-specific pinctrl driver includes the table in its SoC descriptor. Probe-time registration happens in the MediaTek common code; runtime pinmux operations and GPIO IRQ lookup use the static metadata when applying device-tree pin states or servicing GPIO requests.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>`.
- Includes `pinctrl-mtk-common.h`, so it depends on the older MediaTek common pinctrl infrastructure rather than the Paris v2 infrastructure.
- Must match the MT8516 register-range and SoC-data definitions outside this header.

## Integration Points

- Integrated by the MT8516 platform pinctrl driver.
- Device tree consumers refer to these pin/function combinations through the MediaTek binding.
- GPIO and IRQ consumers rely on the EINT mapping supplied per entry.

## Risks

- Many pins are named `EINTn` while their function-0 name is `GPIOn`; software that assumes pin descriptor names and GPIO names are identical may produce confusing diagnostics.
- Several alternate functions are shared across pins or appear with bracketed debug names, which makes manual table edits error-prone.
- The high-numbered storage pins include NAND/MSDC alternatives; wrong mux values can break boot-critical storage.
- Compile success does not validate that the register definitions in the companion driver match these pin numbers.

## Test/Build Signals

- Build the MT8516 pinctrl driver with the legacy MediaTek common code.
- Runtime debugfs pin lists should show 125 pins and expected EINT/GPIO naming.
- Practical validation should cover GPIO interrupts, SPI/I2C, audio muxes, Ethernet pins, and MSDC/NAND-related pin states.
