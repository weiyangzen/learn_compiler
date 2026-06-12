# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sc8280xp-lpass-lpi.c

## Purpose

This file is the SC8280XP LPASS LPI pin controller driver. It describes the low-power audio GPIO pins used for SoundWire, DMIC, I2S, WSA SoundWire, and external master-clock routing, and hands that static description to the shared LPASS LPI pinctrl core.

## Important APIs and Data Structures

- `enum lpass_lpi_functions` defines mux IDs for all exposed LPI functions, including SoundWire TX/RX, four DMIC pairs, three I2S blocks, WSA/WSA2 SoundWire, external MCLK variants, GPIO, and the placeholder mux.
- `sc8280xp_lpi_pins` declares 19 pins named `gpio0` through `gpio18`.
- Per-function `*_groups` arrays map each function name to the GPIO group names where it can appear.
- `sc8280xp_groups` is the `struct lpi_pingroup` table. `LPI_PINGROUP()` provides the pin number, optional slew-rate register index, and up to four mux functions.
- `sc8280xp_functions` is the `struct lpi_function` table built with `LPI_FUNCTION()`.
- `sc8280xp_lpi_data` is the `struct lpi_pinctrl_variant_data` passed through the OF match table to the common LPASS LPI driver.

## Control Flow

This driver is almost entirely declarative. `module_platform_driver(lpi_pinctrl_driver)` registers a platform driver named `qcom-sc8280xp-lpass-lpi-pinctrl`. The OF match table binds `qcom,sc8280xp-lpass-lpi-pinctrl` and supplies `sc8280xp_lpi_data` as match data. Probe and remove are delegated directly to `lpi_pinctrl_probe` and `lpi_pinctrl_remove`, which are implemented by the shared LPASS LPI pinctrl layer.

## Dependencies

The file includes GPIO, module, and platform-device headers, and depends on `pinctrl-lpass-lpi.h` for `struct lpi_pingroup`, `struct lpi_function`, `struct lpi_pinctrl_variant_data`, `LPI_PINGROUP()`, `LPI_FUNCTION()`, `LPI_NO_SLEW`, and the shared probe/remove functions.

## Integration Points

- Device Tree compatible: `qcom,sc8280xp-lpass-lpi-pinctrl`.
- Platform driver name: `qcom-sc8280xp-lpass-lpi-pinctrl`.
- The pin/function/group names are consumed by audio DT pinctrl states and by the common Linux pinctrl APIs.
- SoundWire and I2S consumers depend on the group names matching board DTS pinctrl references exactly.

## Risks

- Several functions share pins, especially SoundWire and MI2S lanes. A wrong mux slot in `sc8280xp_groups` would configure the wrong audio route while still compiling cleanly.
- Some pins use `LPI_NO_SLEW`, while others use explicit slew indices. Incorrect slew metadata could affect audio signal timing or expose unsupported configuration registers.
- The file has no local probe logic, so all runtime validation depends on common LPASS LPI core behavior and the correctness of the variant data.
- Group-name arrays must stay synchronized with `LPI_FUNCTION()` names; mismatch breaks function-to-group lookup.

## Test and Build Signals

The driver advertises an OF module table, module description, GPL license, and a `module_platform_driver()` registration. Build validation should catch missing enum/function names and macro expansion errors. Runtime validation is successful probe on a DT node with `qcom,sc8280xp-lpass-lpi-pinctrl`, visible pinctrl functions/groups, and audio pinmux tests for SoundWire, DMIC, I2S, WSA SoundWire, and external MCLK states.
