# Research: sources/linux/drivers/net/ethernet/alacritech/Kconfig

## Purpose
This Kconfig file declares the Alacritech Ethernet vendor menu and the `SLICOSS` driver option for Alacritech SLIC-based Gigabit Ethernet adapters.

## Important APIs and Data Structures
`NET_VENDOR_ALACRITECH` is a boolean menu guard defaulting to enabled. `SLICOSS` is a tristate driver option named "Alacritech Slicoss support"; it depends on `PCI` and selects `CRC32`.

## Control Flow
Configuration flow first asks whether Alacritech devices should be shown. If enabled, the user can build `SLICOSS` built-in, as a module, or disabled. The help text states module builds produce `slicoss`.

## Dependencies
The driver requires PCI support and CRC32 helpers. The vendor menu itself has no architecture restriction.

## Integration Points
`SLICOSS` controls compilation of `slicoss.o` through the sibling Makefile. The selected `CRC32` matches multicast hash computation in `slicoss.c`. PCI dependency matches the PCI probe/remove lifecycle in the driver.

## Risks
Because the vendor option defaults to yes, the submenu appears by default, but the actual driver still requires explicit `SLICOSS` selection. Firmware availability is not expressed in Kconfig, so a successful build does not imply probe/open success.

## Test and Build Signals
Expected build signals are `CONFIG_SLICOSS=m` producing `slicoss.ko` or `CONFIG_SLICOSS=y` linking the object built-in. Configuration tests should verify that disabling `NET_VENDOR_ALACRITECH` hides the driver prompt and that enabling `SLICOSS` pulls in CRC32.
