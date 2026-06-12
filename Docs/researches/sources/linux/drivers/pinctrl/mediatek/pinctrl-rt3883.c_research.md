# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-rt3883.c

## Purpose

This file defines RT3883 mux metadata and platform-driver registration for the mtmips common pinctrl driver. It covers standard low-speed groups plus RT3883-specific LNA, PCI, and gigabit Ethernet groups.

## Important APIs/Data Structures

- `RT3883_GPIO_MODE_*`: mux field positions, masks, and mux values for UARTF, I2C, SPI, UART1, JTAG, MDIO, GE1, GE2, PCI, and LNA controls.
- Function arrays such as `uartf_grp`, `pci_grp`, `ge1_grp`, and `ge2_grp`: contiguous pin ranges and selectable mux values.
- `rt3883_pinmux_data[]`: sentinel-terminated group table consumed by `mtmips_pinctrl_init()`.
- `rt3883_pinctrl_probe()`: common probe wrapper.
- `rt3883_pinctrl_match[]`: OF match table for `"ralink,rt3883-pinctrl"` and legacy `"ralink,rt2880-pinmux"`.

## Control Flow

The platform driver registers via `core_initcall_sync`. On probe it calls the mtmips common initializer with `rt3883_pinmux_data`. Runtime mux requests route through common mtmips callbacks; multi-bit fields such as UARTF and PCI use group masks and selected function values to update the Ralink GPIO mode register.

## Dependencies

- Linux module, platform-device, and OF APIs.
- `pinctrl-mtmips.h` for table macros and common init.
- The common mtmips implementation for pinctrl registration and system-controller writes.

## Integration Points

- Device tree pinctrl states use function/group names declared in this file.
- PCI group exposes four function values: `"pci-dev"`, `"pci-host2"`, `"pci-host1"`, and `"pci-fnc"`.
- GE1 and GE2 groups cover high pin ranges and integrate Ethernet MAC pinmuxing through the common driver.

## Risks

- PCI and UARTF are multi-bit mux fields; incorrect masks or values can select the wrong hardware mode while still writing a valid register value.
- LNA A/G groups use shifted constants that already include field position, unlike most simple bit-position constants, so table edits require care.
- Large pin ranges for PCI and Ethernet have high board impact if remuxed unintentionally.
- The legacy RT2880-compatible match string can obscure which SoC-specific table is active.

## Test/Build Signals

- Build with mtmips common support.
- Boot on RT3883 should bind this driver and expose the declared groups/functions in pinctrl debug output.
- DTS-level tests should exercise UARTF alternatives, PCI modes, GE1/GE2 muxing, and GPIO fallback for individual groups.
