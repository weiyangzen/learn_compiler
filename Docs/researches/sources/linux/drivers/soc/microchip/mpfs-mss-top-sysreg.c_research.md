# Research: sources/linux/drivers/soc/microchip/mpfs-mss-top-sysreg.c

## Purpose
This driver binds the PolarFire SoC MSS top sysreg block and spawns child devices for reset and device-tree-described subfunctions.

## Important APIs/Data Structures
`mpfs_mss_top_sysreg_devs` is an `mfd_cell` array with `MFD_CELL_NAME("mpfs-reset")`. The probe path uses `devm_mfd_add_devices()` followed by `devm_of_platform_populate()`. The OF match table recognizes `microchip,mpfs-mss-top-sysreg`.

## Control Flow
On probe, the driver registers the static `mpfs-reset` MFD child. If that succeeds, it populates child nodes below the sysreg node from the device tree. Registration uses `module_platform_driver()`.

## Dependencies
The file depends on OF, platform device, syscon, MFD core, and OF platform population. Its Kconfig symbol is `POLARFIRE_SOC_SYSCONS`, which selects `MFD_CORE`.

## Integration Points
It provides the parent for the PolarFire reset driver and any child nodes described beneath the MSS top sysreg block. It is a structural integration driver and does not directly manipulate sysreg registers.

## Risks
Failure to register the MFD child prevents OF child population because probe returns early. Device-tree child compatibility errors are delegated to `devm_of_platform_populate()`. Adding more MFD cells would expand the parent device's blast radius.

## Test/Build Signals
Build with `CONFIG_POLARFIRE_SOC_SYSCONS=y`. Runtime checks should verify that `mpfs-reset` appears and that OF child devices under `microchip,mpfs-mss-top-sysreg` are populated.
