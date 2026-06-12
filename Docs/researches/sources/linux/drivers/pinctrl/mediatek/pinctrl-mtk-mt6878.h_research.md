# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6878.h

## Purpose

This header describes the MediaTek MT6878 pin controller data for the Paris pinctrl framework. It is not executable driver logic; it is a SoC-specific data table that enumerates GPIO pins, alternate functions, drive groups, and external interrupt routing. The common MediaTek Paris driver includes this data when binding the MT6878 compatible pinctrl instance.

## Important APIs/Data Structures

- `mtk_pins_mt6878[]`: static `struct mtk_pin_desc` array covering GPIO0 through GPIO215.
- `MTK_PIN(...)`: creates each pin descriptor with pin number, pin name, EINT function metadata, drive-strength group, and mux functions.
- `MTK_FUNCTION(sel, name)`: maps a mux selector value to a function name such as `SPI7_CLK`, `SCL10`, `MSDC0_DAT7`, or debug monitor signals.
- `MTK_EINT_FUNCTION(0, n)`: records the EINT function selector and EINT number associated with a pin descriptor.
- `DRV_GRP4`: assigns every descriptor in this header to the common drive group used by the Paris data model.
- `eint_pins_mt6878[]`: `struct mtk_eint_pin` table that maps selected GPIO pins to EINT ports, bits, and debounce-capability flags using `MTK_EINT_PIN(...)`.

## Control Flow

There is no runtime control flow in this header. At build time, the C preprocessor expands the descriptor macros into constant tables. At probe time, the common MTK Paris pinctrl code consumes the arrays through SoC data assembled in the corresponding MT6878 driver source, then services pin muxing, GPIO, drive, and EINT operations by looking up entries by pin number and mux selector.

The data flow is:

1. Platform driver matches the MT6878 pinctrl compatible.
2. The matching SoC data points at `mtk_pins_mt6878[]` and the EINT routing table.
3. Generic pinctrl, GPIO, and EINT callbacks translate kernel pin requests into register operations using the common Paris helpers and this header's descriptors.

## Dependencies

- Includes `pinctrl-paris.h`, which defines `struct mtk_pin_desc`, `struct mtk_eint_pin`, `MTK_PIN`, `MTK_FUNCTION`, `MTK_EINT_FUNCTION`, `MTK_EINT_PIN`, and drive group constants.
- Depends on the MTK Paris pinctrl driver source that provides the actual register access, compatible matching, and SoC registration.
- Function names imply integration with many hardware blocks: SPI, I2C, UART, MSDC/eMMC, audio, SPMI, USB, UFS, connectivity, modem, JTAG, debug monitor, and display blocks.

## Integration Points

- Device tree pinctrl states refer to the function/group names exported by the MT6878 driver; those names ultimately come from this descriptor table.
- GPIO consumers rely on the pin numbering being stable from GPIO0 to GPIO215.
- EINT consumers rely on both `MTK_EINT_FUNCTION(...)` inside each pin descriptor and `eint_pins_mt6878[]` for the correct interrupt line, port, bit, and debounce support.
- Debug and manufacturing functions are exposed as alternate mux modes, so board files must avoid accidentally selecting debug/JTAG modes on production pins.

## Risks

- Pin/function selector mismatches are hard to detect at compile time and can silently route a board signal to the wrong peripheral.
- The tail of the pin table includes placeholder GPIO entries with `MTK_FUNCTION(0, NULL)`, so consumers must not assume every numbered pin has a usable GPIO function name.
- `eint_pins_mt6878[]` is sparse after GPIO116 and resumes for GPIO196-GPIO215; missing GPIO117-GPIO195 entries may be intentional, but any board expecting EINT on those pins would fail.
- Every pin is assigned `DRV_GRP4`; if the silicon has per-bank drive groups not captured here, drive-strength requests may be inaccurate.

## Test/Build Signals

- Compile coverage comes from building the MediaTek pinctrl driver with MT6878 support enabled.
- Device tree validation should check that MT6878 board pin states reference valid function names and pin groups.
- Runtime smoke tests should include GPIO direction/value control, muxing for representative peripherals such as I2C/SPI/MSDC, and EINT delivery for pins present in `eint_pins_mt6878[]`.
- Useful failure signals include pinctrl probe errors, unknown pin/function names during device tree parsing, missing IRQ delivery, or peripherals stuck because their pins remain in GPIO/debug mode.
