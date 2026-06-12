# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra124.c

## Purpose
This file supplies Tegra124-specific pinctrl data and platform-driver glue for the shared Tegra pinctrl implementation. Compared with Tegra114, it adds Tegra124 pin/function differences, PCIe/DP/SATA-related groups, and a MIPI pad control pingroup.

## Important APIs/Data Structures
The file defines Tegra124 GPIO-numbered pin IDs followed by non-GPIO pins after `NUM_GPIOS`. `tegra124_pins[]` exposes the pin descriptors.

`enum tegra_mux` and `tegra124_functions[]` define function IDs/names, including Tegra124-specific functions such as `ccla`, `csi`, `dp`, `dsi_b`, `pe`, `pe0`, `pe1`, `sata`, `sys`, `tmds`, `vimclk2`, and `vimclk2_alt`.

`tegra124_groups[]` is built from `PINGROUP()`, `DRV_PINGROUP()`, and `MIPI_PAD_CTRL_PINGROUP()`. The MIPI pad control macro uses a third MMIO bank and exposes a mux-only DSI/CSI selector group.

`tegra124_pinctrl` is the `struct tegra_pinctrl_soc_data` consumed by `tegra_pinctrl_probe()`.

## Control Flow
`arch_initcall(tegra124_pinctrl_init)` registers the platform driver. Probe matches `nvidia,tegra124-pinmux` and calls `tegra_pinctrl_probe(pdev, &tegra124_pinctrl)`.

All runtime pinctrl, pinmux, pinconf, GPIO range, parked-bit, and PM behavior is then handled by the common Tegra driver using this file's tables.

## Dependencies
This file depends on Linux init, OF, platform device, pinctrl/pinmux headers, and `pinctrl-tegra.h`.

It also depends on the platform providing MMIO resources matching the bank assignments encoded in the group table: drive register bank 0, main pingroup bank 1, and MIPI pad control bank 2.

## Integration Points
Device tree binding uses `.compatible = "nvidia,tegra124-pinmux"`. GPIO integration uses `.gpio_compatible = "nvidia,tegra124-gpio"` and `NUM_GPIOS`.

The group table integrates with the common driver by exposing mux choices, register offsets, optional open-drain/ioreset/receiver-select fields, drive-strength/slew fields, and the MIPI pad control selector.

## Risks
This file has high table-density risk. Small errors in register offsets, bank IDs, mux enum values, or field bits affect pinmux and electrical configuration at runtime.

The third-bank MIPI pad control group depends on the platform resource ordering expected by the common driver's MMIO-bank enumeration. If the resource order does not match, the common code writes the wrong bank.

Tegra124 function names and group names are consumed directly by device tree. Renaming or reordering without binding compatibility breaks existing DT pinctrl states.

## Test/Build Signals
Build signals include successful compilation under `CONFIG_PINCTRL_TEGRA124` and link resolution against the shared Tegra core.

Runtime signals include matching `nvidia,tegra124-pinmux`, common probe success, correct registration of all pins/groups/functions, valid Tegra124 DT pin states, and correct handling of the MIPI pad control group on systems with the third MMIO resource.
