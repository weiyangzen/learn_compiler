# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra114.c

## Purpose
This file supplies the Tegra114-specific pin, function, and pingroup data used by the shared Tegra pinctrl implementation. It also registers the Tegra114 platform driver for the `nvidia,tegra114-pinmux` compatible.

## Important APIs/Data Structures
The file defines Tegra114 pin IDs, with GPIO-capable pins first and non-GPIO pins after `NUM_GPIOS`. `tegra114_pins[]` exposes those IDs and names as `struct pinctrl_pin_desc` entries.

`enum tegra_mux` and `tegra114_functions[]` define the numeric function IDs and public function names used by the common driver.

`tegra114_groups[]` is the important SoC table. It is built with `PINGROUP()` for mux/pull/tristate/input/open-drain/lock/ioreset/receiver-select capable groups and `DRV_PINGROUP()` for drive-strength/slew/high-speed/schmitt/low-power drive groups.

`tegra114_pinctrl` is the `struct tegra_pinctrl_soc_data` passed to the common probe routine.

## Control Flow
Initialization occurs through `arch_initcall(tegra114_pinctrl_init)`, which registers `tegra114_pinctrl_driver`. On platform probe, `tegra114_pinctrl_probe()` calls `tegra_pinctrl_probe(pdev, &tegra114_pinctrl)`.

After that handoff, all runtime control flow is in `pinctrl-tegra.c`; this file only supplies immutable data.

## Dependencies
This file depends on Linux init, OF, platform device, pinctrl/pinmux headers, and the local `pinctrl-tegra.h` contract.

It depends on the common Tegra pinctrl object being built because `tegra_pinctrl_probe()` is the only probe implementation used.

## Integration Points
Device tree binding is through `.compatible = "nvidia,tegra114-pinmux"`. GPIO integration uses `.gpio_compatible = "nvidia,tegra114-gpio"` and `.ngpios = NUM_GPIOS`.

The group table integrates Tegra114 register layout with the generic code by providing bank numbers, register offsets normalized by `PINGROUP_REG_A` or `DRV_PINGROUP_REG_A`, bit positions, four mux choices, and unsupported fields marked as `-1`.

## Risks
The file is almost entirely hardware data, so correctness risk is table accuracy. A wrong pin number, group pin list, mux enum, register offset, bank, or bit position causes the common driver to expose or program incorrect hardware state.

The function enum order must match `tegra114_functions[]`, and each group `funcs` entry must reference valid enum values. Any mismatch is visible as wrong function names or wrong mux programming.

`NUM_GPIOS` is derived from the last GPIO-capable pin. If GPIO pin ordering or numbering diverges from the Tegra GPIO driver, GPIO ranges become wrong.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_PINCTRL_TEGRA114` selects the shared Tegra core and successful link of `tegra_pinctrl_probe()`.

Runtime signals include a platform device matching `nvidia,tegra114-pinmux`, successful common probe, correct group/function counts, and valid DT states using Tegra114 function and group names.
