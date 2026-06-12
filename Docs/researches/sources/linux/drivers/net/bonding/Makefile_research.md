# Research: sources/linux/drivers/net/bonding/Makefile

## Purpose
Kernel build recipe for the Ethernet bonding driver. It defines the `bonding.o` composite object when `CONFIG_BONDING` is enabled and enumerates the source objects that make up the bonding module or built-in driver.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_BONDING)`, `bonding-objs`, `proc-$(CONFIG_PROC_FS)`, and the final `bonding-objs += $(proc-y)`. Object members include core, 802.3ad, ALB/TLB, sysfs, debugfs, netlink, options, and optional procfs support.

## Control flow
Kbuild includes `bonding.o` only when `CONFIG_BONDING` is set. `bonding-objs` always pulls in `bond_main.o`, `bond_3ad.o`, `bond_alb.o`, `bond_sysfs.o`, `bond_sysfs_slave.o`, `bond_debugfs.o`, `bond_netlink.o`, and `bond_options.o`. If `CONFIG_PROC_FS` is enabled, `proc-y` expands to `bond_procfs.o`, which is appended to `bonding-objs`.

## Dependencies
This Makefile depends on Kbuild composite-object conventions and the configuration symbols `CONFIG_BONDING` and `CONFIG_PROC_FS`. It also depends on the listed C files compiling into the named object files.

## Integration points
The file is the build integration point tying bonding mode implementations (`bond_3ad.o`, `bond_alb.o`) and management surfaces (`bond_sysfs.o`, `bond_netlink.o`, `bond_debugfs.o`, optional `bond_procfs.o`) into one driver object. Runtime feature availability is partly gated by source-level config checks, but object inclusion starts here.

## Risks
Adding a new bonding source file without updating `bonding-objs` leaves it out of the driver. Optional procfs inclusion is controlled separately from bonding itself, so procfs-only code must remain isolated in `bond_procfs.o`. Link ordering can matter for init/exit references in composite objects, so object list changes should be deliberate.

## Test/build signals
The main build signal is whether Kbuild emits `bonding.o` under `CONFIG_BONDING`. Enabling `CONFIG_PROC_FS` should add `bond_procfs.o` to the composite. There are no test targets in this Makefile.
