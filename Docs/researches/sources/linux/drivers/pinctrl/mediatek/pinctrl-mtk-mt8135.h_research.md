# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8135.h

## Purpose

This header defines the MT8135 pin descriptor database for the legacy MediaTek common pinctrl driver. It lists PINCTRL pins 0 through 202, including package ball names, EINT associations, GPIO fallback modes, and alternate mux functions.

## Important APIs/Data Structures

- `mtk_pins_mt8135[]`: static `struct mtk_desc_pin` array for MT8135.
- `PINCTRL_PIN(number, name)`: identifies the Linux pin number and default pin label.
- `MTK_PIN(...)`: wraps Linux pin data with package ball, SoC name `"mt8135"`, EINT mapping, and mux functions.
- `MTK_EINT_FUNCTION(group, number)`: maps pins to EINT groups and line numbers. MT8135 uses group values such as `0`, `1`, and `2`, not only a single flat EINT space.
- `MTK_FUNCTION(sel, name)`: describes selector values for GPIO, EINT aliases, MSDC, NAND/external bus, audio, USB test, PWM, clock monitor, UART, SPI, I2C, DPI, and debug/test signals.

## Control Flow

There is no runtime branch or function body here. The descriptor array is compiled into the MT8135 pinctrl driver data. During probe, common MTK pinctrl code registers these pins with the Linux pinctrl core. During pin state application, the common code uses the descriptor table to find the selected mux value and then writes the proper registers using SoC-specific register calculations defined outside this header.

## Dependencies

- Includes `<linux/pinctrl/pinctrl.h>` for core pin descriptors.
- Includes `pinctrl-mtk-common.h` for MediaTek descriptor structures and macros.
- Depends on the MT8135 pinctrl integration source for compatible matching, register layout data, and handoff to the generic MTK common pinctrl implementation.

## Integration Points

- Board device trees reference these pins and mux names when setting states for storage, display, audio, USB, I2C, SPI, PWM, and external memory interfaces.
- EINT-capable pins expose interrupt lines through GPIO IRQ translation.
- Package ball names such as `"D21"`, `"G20"`, and `"E3"` connect the software table to hardware schematics.
- The SoC name field `"mt8135"` lets common MediaTek code distinguish this pin table from other legacy SoC tables.

## Risks

- MT8135 uses many explicit EINT function names as alternate mux function strings, so mismatches between EINT mux selector and interrupt metadata can be subtle.
- The file contains dense overlapping storage, NAND, display, and test/debug functions. Incorrect device tree pin states can break boot media, display output, or expose internal test paths.
- Grouped EINT numbering increases the chance of errors if a pin's EINT group or line is transcribed incorrectly.
- Because this header only describes data, unit tests do not verify that package balls or signal names match the hardware datasheet.

## Test/Build Signals

- Build with MT8135 pinctrl support enabled to validate descriptor macro expansion.
- Device tree compile and boot should be checked for pinctrl lookup errors and failed GPIO IRQ requests.
- Runtime checks should include muxing at least one storage interface, one I2C/SPI/UART path, and an EINT-backed GPIO interrupt.
- Regression signals include failed peripheral probe, no interrupt delivery, wrong GPIO numbering, or boot logs reporting invalid pin configuration.
