# Research: sources/linux/drivers/pinctrl/meson/pinctrl-amlogic-c3.c

## Purpose

`pinctrl-amlogic-c3.c` is the SoC data driver for the Amlogic C3 peripheral pin controller. It describes the C3 GPIO pins, alternate-function groups, function-to-group lists, GPIO bank register layout, pinmux register layout, and platform-driver binding needed by the shared Meson pinctrl core.

## Important APIs and data structures

- `c3_periphs_pins[]` enumerates every peripheral-domain pin with `MESON_PIN()`, covering GPIOE, GPIOB, GPIOC, GPIOX, GPIOD, GPIOA, and `GPIO_TEST_N`.
- Many `static const unsigned int ..._pins[]` arrays define one-pin or multi-pin mux groups for UART, I2C, PWM, IR, JTAG, clocks, eMMC/NAND, SPI flash, SPI, SD card, SDIO, PDM, Ethernet LEDs, audio clocks/TDM, and LCD.
- `c3_periphs_groups[]` maps each group to an AXG-style 4-bit mux function selector through the `GROUP(name, func)` macro, while GPIO-only groups use `GPIO_GROUP()`.
- `c3_periphs_functions[]` exposes named pinctrl functions with `FUNCTION(...)` and references the group-name arrays for each peripheral.
- `c3_periphs_banks[]` uses `BANK_DS()` to describe GPIO control registers, IRQ ranges, and drive-strength registers for each bank.
- `c3_periphs_pmx_banks[]` uses `BANK_PMX()` to describe mux-register base offsets consumed by `meson_axg_pmx_ops`.
- `c3_periphs_pinctrl_data` is the final `struct meson_pinctrl_data` passed to the common probe path.

## Control flow

The file is mostly declarative. At module load, `c3_pinctrl_driver` registers a platform driver whose `.probe` is `meson_pinctrl_probe`. Device-tree matching on `amlogic,c3-periphs-pinctrl` selects `c3_periphs_pinctrl_data`. The shared Meson probe then registers pinctrl and GPIO state from the pin, group, function, and bank tables. When a client selects a function, `meson_axg_pmx_ops` reads the selected group's AXG mux data and writes the associated 4-bit function value into the bank selected by `c3_periphs_pmx_banks[]`.

GPIO requests are routed through the same AXG pinmux operations, where mux function zero represents GPIO mode. Pull, direction, input, output, and drive-strength offsets come from the `BANK_DS()` rows. The C3 data also sets `.parse_dt = &meson_a1_parse_dt_extra`, so DT parsing follows the A1-style extra register mapping used by newer periphs-only Meson controllers.

## Dependencies

This file depends on `<dt-bindings/gpio/amlogic-c3-gpio.h>` for numeric pin IDs, `pinctrl-meson.h` for shared Meson pinctrl data structures/macros, and `pinctrl-meson-axg-pmx.h` for AXG pinmux bank/group macros and `meson_axg_pmx_ops`. The runtime path depends on the common `meson_pinctrl_probe` implementation and register maps supplied by the platform device.

## Integration points

The primary external integration is the DT compatible string `amlogic,c3-periphs-pinctrl`. Peripheral device-tree nodes reference the function and group names defined here, such as `uart_a`, `i2c1`, `spi_a`, `emmc`, `sdcard`, or `lcd`. GPIO and interrupt consumers rely on the bank IRQ ranges and register offsets in `c3_periphs_banks[]`. The AXG mux helper integrates through `.pmx_ops` and `.pmx_data`.

## Risks

- Group names in function arrays must exactly match entries in `c3_periphs_groups[]`; typos break DT pinctrl states at runtime.
- Function numbers embedded in `GROUP(..., func)` must match the C3 hardware mux table. A wrong value silently programs a different alternate function.
- Pin IDs and bank ranges must stay consistent with `amlogic-c3-gpio.h`; mismatches can route GPIO or mux operations to the wrong register field.
- `GPIO_TEST_N` is represented as a one-pin bank with its own mux and GPIO register offsets, so off-by-one range mistakes could affect a special test pin rather than a normal GPIO bank.
- The data assumes AXG-style 4-bit-per-pin muxing and A1-style extra DT parsing. Either assumption would be unsafe if applied to a C3-compatible variant with a different register layout.

## Test/build signals

Build signals are successful compilation of this driver with the Meson pinctrl core and the exported `meson_axg_pmx_ops`. Runtime validation includes successful probe of `amlogic-c3-pinctrl`, registration of the `periphs-banks` pinctrl device, GPIO line enumeration matching the C3 binding, and working DT pinctrl states for high-risk shared banks such as eMMC/NAND/SPI flash, SD card, UART, I2C, and LCD. Useful negative signals are probe failures from missing regmaps, unresolved group names in DT, or peripherals appearing on the wrong pads after mux selection.
