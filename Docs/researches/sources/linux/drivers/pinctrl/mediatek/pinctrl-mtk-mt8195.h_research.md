# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8195.h

## Purpose

This header is the MT8195 SoC pin descriptor table for the MediaTek Paris pinctrl stack. It declares `mtk_pins_mt8195[]`, a 165-entry static `struct mtk_pin_desc` array that names each GPIO, maps each pin to its external interrupt number, assigns a drive-strength group, and enumerates mux function alternatives used by the common Paris driver.

## Important APIs/Data Structures

- `mtk_pins_mt8195[]`: SoC-local pin metadata table consumed by an MT8195 platform driver through `struct mtk_pin_soc`.
- `MTK_PIN(...)`: Paris descriptor macro from `pinctrl-paris.h`; expands to a `struct mtk_pin_desc` with `.number`, `.name`, `.eint`, `.drv_n`, and a sentinel-terminated `.funcs` array.
- `MTK_EINT_FUNCTION(...)`: encodes the EINT mux selector and EINT line number for GPIO-to-IRQ translation.
- `MTK_FUNCTION(...)`: maps a numeric mux value to a function name such as GPIO, I2C, SPI, audio, display, debug, or storage signals.
- `DRV_GRP4` and `DRV_FIXED`: drive group identifiers used by the MediaTek common v2 pin configuration helpers.

## Control Flow

This file has no executable control flow. At compile time it builds the static descriptor array. At runtime, the including MT8195 pinctrl driver passes this array to the Paris probe path; `mtk_paris_pinctrl_probe()` copies the pin names/numbers into the generic pinctrl descriptor, builds one group per pin, and later uses each pin's `.funcs`, `.eint`, and `.drv_n` fields during mux, GPIO, IRQ, and pinconf operations.

## Dependencies

- Includes `pinctrl-paris.h`, which supplies the descriptor macros and the Paris probe declaration.
- Depends on data types from `pinctrl-mtk-common-v2.h` through `pinctrl-paris.h`.
- The drive group constants and EINT conventions must match the SoC register-range data supplied by the companion MT8195 pinctrl C file.

## Integration Points

- Integrated through the MT8195-specific platform driver that references `mtk_pins_mt8195[]` in its SoC data.
- The Paris common driver uses the table for `pinmux` validation, debugfs pin display, GPIO direction/value operations, drive strength, pull settings, and `gpio_to_irq`.
- Device tree `pinmux` values must use pin numbers and function numbers that exist in this table.

## Risks

- A wrong mux value or function name silently points board DTS users at the wrong hardware signal.
- EINT numbers are data-only here; incorrect EINT mappings break interrupts even if GPIO muxing still works.
- Pins near the end of the table include `MTK_FUNCTION(0, NULL)` or limited GPIO-only entries, so assumptions that every pin has a named GPIO function can be fragile.
- The table must remain aligned with the register field tables elsewhere; this header alone cannot validate drive, bias, or mode register offsets.

## Test/Build Signals

- Build coverage comes from compiling the MT8195 pinctrl driver with the Paris common driver.
- Useful runtime signals are successful pinctrl registration, `gpiochip` registration, valid `/sys/kernel/debug/pinctrl/.../pinmux-pins` output, and working DTS pin states for I2C/SPI/audio/display/storage pins.
- Negative test signals include `invalid function` errors from the Paris driver when a DTS requests a mux value not listed for a pin.
