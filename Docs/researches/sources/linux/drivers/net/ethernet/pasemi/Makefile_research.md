# Research: sources/linux/drivers/net/ethernet/pasemi/Makefile

## Purpose
This Makefile builds the PA Semi Ethernet MAC driver when `CONFIG_PASEMI_MAC` is enabled.

## Important APIs/Data Structures
`obj-$(CONFIG_PASEMI_MAC) += pasemi_mac_driver.o` defines the final kbuild target. `pasemi_mac_driver-objs := pasemi_mac.o pasemi_mac_ethtool.o` combines the core driver and ethtool support into one object.

## Control Flow
When `PASEMI_MAC` is selected as built-in or module, kbuild compiles `pasemi_mac.o` and `pasemi_mac_ethtool.o`, then links them into `pasemi_mac_driver.o`. If the symbol is unset, this directory contributes no objects.

## Dependencies
The Makefile depends on the `PASEMI_MAC` Kconfig symbol and the presence of the two source files named in the object list. The Kconfig dependency on PHYLIB supplies expected PHY support for the compiled driver.

## Integration Points
The Makefile is the build bridge from PA Semi Kconfig to the driver implementation. Its object grouping means ethtool support is always linked with the main PA Semi MAC driver when enabled.

## Risks
The comment says "A Semi" rather than "PA Semi", but this is cosmetic. Source renames or splits must be reflected in `pasemi_mac_driver-objs`; otherwise kbuild will fail or omit required code.

## Test/Build Signals
With `CONFIG_PASEMI_MAC=m`, kbuild should produce the PA Semi MAC module object from both listed components. With `CONFIG_PASEMI_MAC=y`, both objects should link built-in. With the symbol unset, no objects should be emitted from this directory.
