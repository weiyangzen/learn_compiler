# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6893.h

## Purpose

This header provides the MT6893 SoC pin descriptor table for the MediaTek Paris pinctrl framework. It enumerates GPIO0 through GPIO226 and their alternate mux functions so the shared pinctrl driver can expose MT6893 pin multiplexing to device tree consumers.

## Important APIs/Data Structures

- `mtk_pins_mt6893[]`: static `struct mtk_pin_desc` array containing the MT6893 pin database.
- `MTK_PIN(...)`: describes each physical pin/GPIO number, EINT mapping, drive group, and mux options.
- `MTK_EINT_FUNCTION(0, n)`: records the EINT selector and interrupt number. Most entries map one-to-one with the GPIO number, with reserved tail entries using EINT numbers 216-220 and 222-223.
- `DRV_GRP4`: common drive group used by all descriptors in this file.
- `MTK_FUNCTION(sel, name)`: lists mux selector values for peripheral roles, including SPI, I2S/TDM, PCM, MSDC, SPMI, UART, I2C, UFS, display, modem, connectivity, JTAG, and debug monitor signals.

## Control Flow

The header contains no procedural logic. The build includes it into the MT6893 pinctrl driver data path, where macro expansion produces the static descriptor array. During platform probe, common Paris code registers the pins, then later pinctrl state selection performs table lookups against `mtk_pins_mt6893[]` to convert a requested function into the register-level mux value.

## Dependencies

- Includes `pinctrl-paris.h` for the Paris descriptor types and construction macros.
- Requires the corresponding MT6893 pinctrl driver source to wrap this table in SoC registration data.
- Relies on Linux pinctrl core behavior through the common MediaTek Paris implementation, not through direct code in this header.

## Integration Points

- Board device trees depend on this file's function names when configuring display, storage, audio, connectivity, and low-speed bus pins.
- The table is the authoritative mapping between kernel-visible GPIO numbers and MT6893 mux selector values.
- EINT metadata is used by GPIO IRQ handling for external interrupt requests routed through the pin controller.
- Peripheral drivers indirectly depend on this file when their device tree pinctrl states select functions like `MSDC0_CLK`, `SPMI_SCL`, `URXD0`, `SPI1_A_CLK`, or audio bus signals.

## Risks

- A wrong mux selector or string can compile successfully but break the associated board function at runtime.
- Reserved tail pins GPIO220-GPIO226 use `MTK_FUNCTION(0, NULL)`, so consumers must handle unnamed function-0 entries and avoid requesting them by ordinary GPIO function name.
- The file has no separate `mtk_eint_pin` table unlike MT6878 in this work group; maintainers need to confirm whether the MT6893 integration source supplies all extra EINT information elsewhere or relies solely on descriptor metadata.
- Many pins multiplex safety-critical or debug paths, such as JTAG, UFS, USB VBUS, modem, and connectivity pins. Device tree mistakes can disable boot media or expose debug functionality.

## Test/Build Signals

- Build with MT6893 pinctrl support enabled to catch macro/type regressions from `pinctrl-paris.h`.
- Device tree compile and boot logs should be checked for unknown pin/function errors.
- Runtime tests should cover representative mux families: MSDC0, I2C, SPI, UART, audio, and EINT-capable GPIOs.
- Peripheral probe failures, missing interrupts, or storage/connectivity timeouts are strong indicators of descriptor or board-state mismatch.
