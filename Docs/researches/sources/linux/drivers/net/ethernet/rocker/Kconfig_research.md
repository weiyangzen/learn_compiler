# Research: sources/linux/drivers/net/ethernet/rocker/Kconfig

## Purpose
This file defines the Kconfig menu entries for Rocker Ethernet switch devices. It exposes a vendor gate and the actual experimental Rocker switch driver option.

## Important APIs/Data Structures
`config NET_VENDOR_ROCKER` is a boolean vendor menu gate defaulting to enabled. `config ROCKER` is the tristate driver option for the Rocker switch driver. It depends on `PCI`, `NET_SWITCHDEV`, and `BRIDGE`, and selects `CRC32`.

## Control Flow
Kconfig control flow is simple: if `NET_VENDOR_ROCKER` is disabled, the Rocker-specific driver prompt is hidden. If enabled, users can choose `ROCKER` built-in, module, or disabled subject to its dependency expression.

## Dependencies
The driver configuration requires PCI support, switchdev infrastructure, and bridge support. CRC32 is selected automatically when `ROCKER` is enabled.

## Integration Points
The `CONFIG_ROCKER` symbol feeds the Rocker `Makefile`, which builds `rocker.o` from the Rocker implementation files. The help text documents that modular builds produce a module named `rocker`.

## Risks
The vendor gate defaults to `y`, so the driver prompt is visible whenever dependencies allow it. Because `ROCKER` is marked experimental in the prompt and depends on switchdev/bridge, defconfig changes should avoid enabling it on systems without the expected software switching stack.

## Test/Build Signals
Build signals are Kconfig resolving `CONFIG_ROCKER=y` or `m` only when `PCI`, `NET_SWITCHDEV`, and `BRIDGE` are enabled, and the Makefile then producing the `rocker` object or module. Menu testing should confirm disabling `NET_VENDOR_ROCKER` hides the Rocker driver prompt.
