# Research: sources/linux/drivers/edac/edac_module.c

## Purpose
This file is the EDAC core module bootstrap for the Linux EDAC subsystem. It creates the top-level `edac` sysfs bus, clears stale PCI parity state during startup, initializes memory-controller sysfs and debugfs support, and brings up the shared EDAC workqueue used by polling drivers.

## Important APIs/Data Structures
- `edac_op_state_to_string(int opstate)`: converts EDAC runtime mode constants into printable strings.
- `edac_get_sysfs_subsys(void)`: exports the `edac` bus object so other EDAC components can attach sysfs state under `/sys/devices/system/edac`.
- `edac_subsys`: static `bus_type` representing the EDAC subsystem root.
- `edac_debug_level`: debug parameter exported when `CONFIG_EDAC_DEBUG` is enabled.
- Entry points: `edac_init()` via `subsys_initcall`, and `edac_exit()` via `module_exit`.

## Control Flow
Initialization starts in `edac_init()`. It logs the EDAC version, registers the `edac` subsystem bus, clears existing PCI parity bits with `edac_pci_clear_parity_errors()`, initializes EDAC memory-controller sysfs, enables debugfs support, and finally creates the shared workqueue. Failures unwind in reverse order. Shutdown tears down the workqueue, MC sysfs, debugfs, and bus registration.

## Dependencies
- Linux module/core headers and `linux/edac.h`.
- Internal EDAC interfaces from `edac_mc.h` and `edac_module.h`.
- Runtime helpers implemented elsewhere: `edac_mc_sysfs_init/exit`, `edac_workqueue_setup/teardown`, `edac_debugfs_init/exit`, and PCI parity helpers.

## Integration Points
- Supplies the sysfs root used by `edac_pci_sysfs.c` and MC/device EDAC code.
- Establishes global startup ordering for all EDAC drivers.
- Exports `edac_get_sysfs_subsys()` and, in debug builds, the debug level knob.

## Risks
- Startup assumes PCI parity should be cleared once globally; the comment notes hotplugged devices are not initially cleared here.
- Partial-init unwind paths must stay consistent with later subsystem changes.
- Debug parameter validation is only compiled in under `CONFIG_EDAC_DEBUG`, so behavior differs by build.

## Test/Build Signals
- Built as the EDAC core module and entered with `subsys_initcall`.
- `CONFIG_EDAC_DEBUG` changes exported symbols and module parameters.
- Successful operation implies sysfs root creation plus MC/debugfs/workqueue setup; there are no self-tests in this file.
