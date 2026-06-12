# Research: sources/linux/drivers/parport/procfs.c

## Purpose
`procfs.c` exposes parport and pardevice settings/state through sysctl paths under `dev/parport`. It registers default tunables, per-port hardware/status entries, optional IEEE 1284 autoprobe metadata, and per-device timeslice controls.

## Important APIs and Data Structures
- `parport_proc_register()` and `parport_proc_unregister()` manage per-port sysctl tables.
- `parport_device_proc_register()` and `parport_device_proc_unregister()` manage per-pardevice sysctl tables.
- `parport_default_proc_register()` registers global defaults and initializes the parport bus; the exit function unregisters defaults and the bus.
- Template structures `parport_sysctl_table`, `parport_device_sysctl_table`, and `parport_default_sysctl_table` hold copied `struct ctl_table` arrays and headers.
- Handler functions such as `do_active_device()`, `do_hardware_*()`, and `do_autoprobe()` format read-only state.

## Control Flow
With both `CONFIG_SYSCTL` and `CONFIG_PROC_FS`, init registers `dev/parport/default`, then calls `parport_bus_init()`. When a port is announced, `parport_proc_register()` duplicates the template, binds handler `extra1`/`extra2` pointers to the concrete port and probe info, registers `dev/parport/<port>/devices`, then registers `dev/parport/<port>`. When the first device on a port is registered, `parport_device_proc_register()` creates `dev/parport/<port>/devices/<device>` with a writable timeslice entry. Unregister functions clear owner pointers, unregister headers, and free copied table memory. Without sysctl/procfs, all register/unregister routines are no-ops except bus init/exit.

## Dependencies
The file depends on sysctl/procfs support, parport core globals `parport_default_timeslice` and `parport_default_spintime`, `struct parport`/`struct pardevice`, and `parport_bus_init()`/`parport_bus_exit()` from the sharing core.

## Integration Points
`share.c` calls the port and device register/unregister routines as ports and devices are announced or removed. IEEE 1284 probe data from `probe.c` becomes visible through `autoprobe*` entries when configured. The default init path also owns registration of the parport bus type, so procfs support and bus lifetime are tied in this file.

## Risks
Sysctl templates are copied and then patched with live object pointers; stale pointers or missing unregister calls would expose freed data. Registration has multiple allocation and sysctl-header failure points that must unwind correctly. Read handlers manually copy into user buffers and must honor `*ppos`/`*lenp`. The `modes` handler prints `TRISTATE` twice, which looks like a cosmetic bug or legacy oversight.

## Test and Build Signals
Build signals should include sysctl/procfs enabled and disabled. Runtime validation includes presence of `dev/parport/default`, per-port base/irq/dma/modes/spintime entries, optional autoprobe entries, per-device timeslice entries, and clean removal after port/device unregister. Boundary tests should exercise min/max handlers for timeslice and spintime.
