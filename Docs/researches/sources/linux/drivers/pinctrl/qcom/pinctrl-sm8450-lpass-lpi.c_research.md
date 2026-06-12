# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8450-lpass-lpi.c

## Purpose

This file describes the Qualcomm SM8450 LPASS LPI GPIO pin controller. It provides variant data for low-power audio pins used by SoundWire, DMIC, I2S/MI2S, SLIMbus, WSA SoundWire, external master clocks, and GPIO mode.

## Important APIs/data structures

- `enum lpass_lpi_functions` defines the mux IDs for SM8450 LPASS LPI functions, including DMIC1-4, I2S1-4, SoundWire, WSA/WSA2 SoundWire, SLIMbus, external MCLK variants, GPIO, and placeholder `_`.
- `sm8450_lpi_pins` declares 23 LPI pins named `gpio0` through `gpio22`.
- Function group arrays map functions to legal pins, for example `swr_tx_data_groups`, `qua_mi2s_data_groups`, `i2s3_data_groups`, `slimbus_data_groups`, and `ext_mclk1_*_groups`.
- `sm8450_groups` is the `struct lpi_pingroup` table. Each `LPI_PINGROUP` entry gives a pin number, optional slew offset or `LPI_NO_SLEW`, and up to four alternate functions.
- `sm8450_functions` is the `struct lpi_function` table exported to the common LPASS LPI implementation.
- `sm8450_lpi_data` packages pins, groups, and functions for the OF match table.

## Control flow

`module_platform_driver(lpi_pinctrl_driver)` registers the platform driver. A device-tree node compatible with `qcom,sm8450-lpass-lpi-pinctrl` matches `lpi_pinctrl_of_match`; the match entry passes `sm8450_lpi_data` as variant data. Probe and remove are shared functions, `lpi_pinctrl_probe` and `lpi_pinctrl_remove`, so this file's role is table-driven hardware description.

Several lower-numbered SoundWire/I2S pins include numeric slew offsets such as `0`, `2`, `4`, `8`, `10`, `12`, `16`, `18`, `20`, and `22`. Other pins use `LPI_NO_SLEW` where no slew-control register is described.

## Dependencies

- Linux GPIO, module, and platform-device headers.
- `"pinctrl-lpass-lpi.h"` for LPASS LPI pinctrl structures, macros, variant-data contract, and common probe/remove functions.
- Device-tree compatible string `qcom,sm8450-lpass-lpi-pinctrl`.
- Audio and sound-card DTS nodes that select the listed LPASS LPI groups and functions.

## Integration points

- Audio users consume the function/group names for SoundWire TX/RX, WSA and WSA2 SoundWire, DMIC1-4, I2S1-4, SLIMbus, quad MI2S, and external MCLK routing.
- The GPIO framework is available through the shared LPI pinctrl provider for pins configured as GPIO.
- This driver is independent from the main SM8450 TLMM pinctrl provider; it covers the LPASS low-power audio island only.

## Risks

- SM8450 adds more pins and functions than SM8250 LPI. Function enum order, `LPI_FUNCTION` order, and `LPI_PINGROUP` mux names must stay synchronized.
- Several pins are shared across mutually exclusive audio roles, such as SoundWire, MI2S, SLIMbus, DMIC, and external MCLK. Incorrect DTS group selection can create routing conflicts.
- Numeric slew offsets are hardware-specific; a wrong offset can tune or write the wrong slew-control field.
- Formatting inconsistencies in a few group arrays are harmless to C but can obscure table review, especially around adjacent SLIMbus and I2S entries.

## Test/build signals

- Compile coverage should catch missing LPI mux enum values, invalid macro arguments, and platform-driver declaration errors.
- Boot tests should verify binding to `qcom,sm8450-lpass-lpi-pinctrl` and successful registration of the LPI pinctrl/GPIO provider.
- Audio validation should exercise SoundWire, WSA2, DMIC4, I2S3/I2S4, SLIMbus, and external MCLK paths because those are SM8450-specific expansions.
- Pin configuration tests should cover both numeric slew-offset pins and `LPI_NO_SLEW` pins.
