# Research: sources/linux/drivers/net/ethernet/mellanox/Kconfig

## Purpose
This Kconfig file gates the Mellanox Ethernet driver menu and includes the per-driver Kconfig files for mlx4, mlx5, mlxsw, mlxfw, and BlueField Gigabit Ethernet.

## Important APIs/Data Structures
The central config symbol is `NET_VENDOR_MELLANOX`, a boolean menu option defaulting to `y` and depending on `PCI || I2C`. It is not a runtime API, but it controls whether subordinate Mellanox driver configuration questions are visible.

## Control Flow
Kconfig control flow is simple: if `NET_VENDOR_MELLANOX` is enabled, the file sources the listed child Kconfig files. If disabled, specific Mellanox card options are skipped while the kernel build system otherwise continues.

## Dependencies
The vendor menu depends on PCI or I2C availability. Child dependencies are delegated to the sourced files, including `mlx4/Kconfig` in this work item.

## Integration Points
This file integrates with `sources/linux/drivers/net/ethernet/mellanox/Makefile`, where selected symbols drive object directory inclusion. It also makes `mlx4/Kconfig` reachable, which defines `MLX4_CORE`, `MLX4_EN`, and related options.

## Risks
Because the vendor symbol only hides questions and does not directly build code, users can misinterpret it as a hard module switch. Adding a new Mellanox driver requires both a `source` line here and a Makefile object rule. Dependency drift between child Kconfig files and Makefiles can make options visible without producing objects, or vice versa.

## Test/Build Signals
Configuration tests should verify that Mellanox options appear when PCI or I2C is enabled and disappear when `NET_VENDOR_MELLANOX=n`. Build tests should verify that enabling child symbols results in matching directory traversal from the Mellanox Makefile.
