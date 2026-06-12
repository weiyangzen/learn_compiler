# Research: sources/linux/drivers/mtd/lpddr/Makefile

## Purpose
This Makefile wires LPDDR-related Kconfig symbols to object files in the MTD build.

## Important APIs/Data Structures
There are no runtime APIs here. The build rules map `CONFIG_MTD_QINFO_PROBE` to `qinfo_probe.o`, `CONFIG_MTD_LPDDR` to `lpddr_cmds.o`, and `CONFIG_MTD_LPDDR2_NVM` to `lpddr2_nvm.o`.

## Control Flow
Kbuild evaluates the `obj-$(CONFIG_...)` assignments and includes the selected objects in the kernel or module build according to each tristate value.

## Dependencies
The dependencies are owned by `Kconfig`; this file assumes those symbols are already validated. The functional dependency is that `qinfo_probe.o` can call `lpddr_cmdset()` from `lpddr_cmds.o` when LPDDR support is enabled.

## Integration Points
The Makefile is the integration point between configuration and the source files in `drivers/mtd/lpddr`. It ensures QINFO probing, LPDDR command handling, and LPDDR2-NVM platform support can be built independently where Kconfig permits.

## Risks
Incorrect object ordering or missing object selection would break probe-to-command-set linkage. Because `MTD_LPDDR` selects `MTD_QINFO_PROBE`, both objects are normally built together for LPDDR flash.

## Test/Build Signals
A build with `CONFIG_MTD_LPDDR=m` should produce LPDDR and QINFO modules/objects. A build with `CONFIG_MTD_LPDDR2_NVM=m` should produce `lpddr2_nvm.o`.
