# Research: sources/linux/drivers/net/ethernet/meta/fbnic/Makefile

## Purpose
This Makefile defines the object composition of the Meta Host Network Interface driver.

## Important APIs/Data Structures
`obj-$(CONFIG_FBNIC) += fbnic.o` creates a built-in or module target. `fbnic-y` lists component objects: CSR, debugfs, devlink, ethtool, firmware, firmware log, hardware stats, hwmon, IRQ, MAC, netdev, PCI, phylink, RPC, MDIO, time, TLV, and TX/RX modules.

## Control Flow
Kbuild links all `fbnic-y` objects into `fbnic.o` whenever `CONFIG_FBNIC` is enabled. The object order is explicit and ends with a comment marking the object list end.

## Dependencies
The file depends on `CONFIG_FBNIC` from Kconfig and on every listed `.c` file existing and compiling into a corresponding object. The object list reflects dependencies selected in Kconfig, including devlink, PHYLINK, PCS, page-pool, PLDM firmware, PTP, hwmon, MDIO, and debugfs-related code paths.

## Integration Points
The parent Meta Makefile descends into this directory. Driver entry points and shared declarations come from `fbnic.h` and sibling headers. The final `fbnic.o` module name matches the Kconfig help text.

## Risks
Missing an object from `fbnic-y` can cause unresolved symbols or disabled functionality. Adding an object without matching Kconfig dependencies can break builds on minimal configs. Object order rarely matters for normal linking but can affect initcall ordering only if code relies on linker section ordering.

## Test/Build Signals
Primary build signal is successful link of `fbnic.o` or `fbnic.ko` with all listed objects. Incremental builds should recompile only changed component objects and relink the aggregate target.
