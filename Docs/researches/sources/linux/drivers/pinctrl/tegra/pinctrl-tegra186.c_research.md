# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra186.c

## Purpose

This file supplies the Tegra186-specific pin controller description consumed by the shared Tegra pinctrl core. It is almost entirely static SoC data: pin IDs, pin names, mux function names, per-pin group register layouts, drive-strength fields, and platform-device match data for the main and always-on pinmux register blocks.

## Important APIs/Data Structures

- `tegra186_pins` and `tegra186_aon_pins` are `struct pinctrl_pin_desc` arrays that expose the main and AON pins to the generic pinctrl subsystem.
- `enum tegra_mux_dt` and `tegra186_functions` define the mux selector IDs and their device-tree-facing names, including reserved slots plus interfaces such as UART, I2C, CAN, I2S, SDMMC, EQOS, QSPI, USB, and UFS.
- `PIN_PINGROUP_ENTRY_*`, `DRV_PINGROUP_ENTRY_*`, and `PINGROUP` build `struct tegra_pingroup` initializers. Each group records pin membership, up to four mux functions, mux/pull/tristate register offsets, bank IDs, bit positions, drive-down/drive-up widths, slew-rate fields, open-drain, Schmitt, low-power, pre-emphasis, and reset-related capabilities.
- `tegra186_pinctrl` and `tegra186_pinctrl_aon` are the exported `struct tegra_pinctrl_soc_data` instances. Both set `schmitt_in_mux`, `drvtype_in_mux`, and `sfsel_in_mux`; both leave `hsm_in_mux` false.
- `tegra186_pinctrl_of_match` maps `"nvidia,tegra186-pinmux"` to the main data block and `"nvidia,tegra186-pinmux-aon"` to the AON data block.

## Control Flow

- Driver initialization is minimal. `tegra186_pinctrl_init()` registers `tegra186_pinctrl_driver` through `arch_initcall`.
- When a matching platform device probes, `tegra186_pinctrl_probe()` retrieves the selected SoC data pointer with `of_device_get_match_data(&pdev->dev)`.
- Probe then delegates all runtime setup to `tegra_pinctrl_probe(pdev, soc)`. This file does not perform direct register I/O; it describes how the shared Tegra pinctrl implementation should interpret the register space.
- The main and AON compatibles follow the same probe path but receive different pin and group arrays. The function-name table is shared between both banks.

## Dependencies

- Linux platform and OF infrastructure: `<linux/platform_device.h>`, `<linux/of.h>`, and `of_device_get_match_data`.
- Generic pinctrl and pinmux declarations: `<linux/pinctrl/pinctrl.h>` and `<linux/pinctrl/pinmux.h>`.
- Shared Tegra pinctrl declarations from `"pinctrl-tegra.h"`, including `struct tegra_pingroup`, `struct tegra_pinctrl_soc_data`, `tegra_pinctrl_probe`, and the field meanings used by the group macros.
- Compile-time table construction depends on `PINCTRL_PIN`, `ARRAY_SIZE`, and the macro-generated pin arrays present earlier in this file.

## Integration Points

- Device tree selects this file's data through the two compatible strings in `tegra186_pinctrl_of_match`.
- Board pin configuration nodes use group names from `tegra186_groups` or `tegra186_aon_groups` and function names from `tegra186_functions`.
- The GPIO/SFIO path is represented by `sfsel_bit` and `TEGRA_MUX_GPIO` entries; integration with actual GPIO numbering is handled outside this file.
- Consumer drivers for UART, I2C, SDMMC, EQOS, QSPI, display, audio, CAN, USB, and UFS depend on these tables being consistent with their pinctrl states in device tree.
- Main and AON pinmux devices are separate integration points because they have separate pin lists and register regions even though they share the same platform driver.

## Risks

- The file is table-driven, so most failures come from data mismatch rather than control-flow bugs: wrong register offsets, banks, bit positions, or function slots can silently program the wrong pin behavior.
- Empty pin arrays for some non-GPIO or companion groups can be intentional, but they are easy to confuse with missing coverage when adding or auditing groups.
- The main and AON enum values are declared separately but share names such as `TEGRA_PIN_SOC_PWR_REQ`; accidental reordering can break pin descriptor IDs because `PINCTRL_PIN` uses those numeric IDs directly.
- Many unsupported fields use `-1` sentinels. A bad sentinel in a configurable field can either hide a valid capability or make the shared core touch an invalid register field.
- The common `tegra186_functions` table must stay ordered with `enum tegra_mux_dt`; reordering one without the other changes the meaning of mux values across all groups.

## Test/Build Signals

- Build signal: this file should compile as part of the Tegra pinctrl driver set with no missing macro fields in `struct tegra_pingroup` or `struct tegra_pinctrl_soc_data`.
- Probe signal: kernels with Tegra186 device-tree nodes using `"nvidia,tegra186-pinmux"` and `"nvidia,tegra186-pinmux-aon"` should bind to `tegra186-pinctrl`.
- Runtime signal: pinctrl state application for representative main and AON peripherals should select expected functions, pull states, tristate settings, input enable, open-drain, Schmitt, and drive strengths.
- Regression signal: changes to group ordering, mux enum ordering, or register offsets require hardware or register-dump validation because ordinary compile tests cannot prove the table matches the SoC manual.
