# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8173.h

## Purpose

This header describes the MT8173 pin database for the legacy MediaTek common pinctrl driver. It provides PINCTRL pins 0 through 134 with GPIO modes, EINT mappings, and alternate functions used by MT8173 board device trees.

## Important APIs/Data Structures

- `mtk_pins_mt8173[]`: static `struct mtk_desc_pin` array for MT8173.
- `PINCTRL_PIN(number, name)`: Linux pinctrl-core pin identity embedded in each descriptor.
- `MTK_PIN(...)`: wraps each pin with package ball information, the SoC name string `"mt8173"`, EINT mapping, and mux selector names. The package ball field is `NULL` in this header.
- `MTK_EINT_FUNCTION(0, n)`: gives the EINT line associated with each pin.
- `MTK_FUNCTION(sel, name)`: describes alternate functions for GPIO, IRDA, I2S, UART, USB VBUS, SPI flash, debug monitor, I2C, PCM, MSDC, DPI/display, and related SoC signals.

## Control Flow

This file contains no executable control flow. Its descriptors are compiled into the MT8173 pinctrl support code. At runtime, the common MTK driver registers the pins with the pinctrl core and uses these descriptors to resolve requested pin functions into mux selector values during pin state changes.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>` for `PINCTRL_PIN`.
- Includes `pinctrl-mtk-common.h` for `struct mtk_desc_pin` and the MediaTek descriptor macros.
- Depends on the MT8173 pinctrl driver source for compatible matching, register layout, and common operation wiring.

## Integration Points

- Device tree pinctrl states reference the pin labels and function names in this table.
- GPIO and IRQ users rely on the EINT metadata for pins 0-134.
- Board peripherals such as audio, display, USB, UART, I2C, SPI, MSDC, and IRDA integrate indirectly through the mux names listed here.
- The shared `pinctrl-mtk-common` implementation interprets this header's data and performs the actual hardware register writes.

## Risks

- Package ball information is not present, so board review cannot validate schematic-to-pin mappings from this file alone.
- Many function names use legacy suffix conventions such as `SPI_CK_3_` and `DBG_MON_A_20_`; binding or device tree spelling mismatches can cause configuration failures.
- EINT mapping is broad and one-to-one by pin number, which should be checked against silicon documentation for pins that may have limited interrupt capability.
- Storage, display, audio, USB, and debug functions overlap on shared pins, making mux mistakes visible as subsystem failures rather than compile errors.

## Test/Build Signals

- Build the MT8173 pinctrl driver path to validate macro expansion and descriptor layout.
- Device tree validation and boot logs should be checked for invalid pinctrl state names.
- Runtime tests should cover GPIO, EINT IRQ delivery, and muxing for representative peripherals such as I2C, UART, MSDC, and display/audio pins.
- Expected regression signals include failed pinctrl state selection, missing GPIO interrupts, peripheral probe failures, or pins remaining in GPIO mode when a peripheral function was requested.
