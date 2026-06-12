# Research: sources/linux/drivers/ptp/ptp_clock.c

## Purpose
`ptp_clock.c` implements the core Linux PTP Hardware Clock class. It registers `/dev/ptpN` POSIX clocks, wires clock operations to driver callbacks, manages PPS sources, event queues, debugfs, virtual-clock support, auxiliary workers, and exported lookup/helper APIs.

## Important APIs/Data Structures
- `const struct class ptp_class` defines the `ptp` device class and sysfs groups.
- `ptp_devt` and `ptp_clocks_map` allocate character-device numbers and PHC indices.
- `struct ptp_clock` owns the POSIX clock, device, driver `ptp_clock_info`, queues, pin mutexes, PPS source, worker, virtual-clock bookkeeping, and lifecycle flags.
- Exported APIs include `ptp_clock_register()`, `ptp_clock_unregister()`, `ptp_clock_event()`, `ptp_clock_index()`, `ptp_clock_index_by_of_node()`, `ptp_clock_index_by_dev()`, `ptp_find_pin()`, `ptp_find_pin_unlocked()`, `ptp_schedule_worker()`, and `ptp_cancel_worker_sync()`.

## Control Flow
Module init registers the PTP class and allocates a major/minor range. `ptp_clock_register()` validates required callbacks, allocates an index via xarray, initializes the default timestamp queue, pin and vclock locks, optional cycle callbacks, optional auxiliary kworker, pin sysfs groups, PPS source, device, POSIX clock, and debugfs entries. POSIX clock operations delegate get/set/adjtime to driver callbacks while enforcing freerun and range checks. `ptp_clock_event()` fans EXTTS/EXTOFF events to subscribed queues and sends PPS events to the PPS subsystem. Unregister marks the clock defunct, wakes readers, unregisters the POSIX clock, disables events, destroys worker/PPS state, and lets device release free allocations.

## Dependencies
The core depends on POSIX clock infrastructure, PPS, debugfs, xarray, sysfs pin helpers from `ptp_sysfs.o`, virtual-clock helpers from `ptp_vclock.o`, and driver-provided `struct ptp_clock_info` callbacks. It includes `ptp_private.h` for internal structures and helpers.

## Integration Points
Every PTP hardware/virtual driver registers its `ptp_clock_info` here. `ptp_chardev.c` supplies ioctl/open/read operations installed in `ptp_clock_ops`. Network timestamping drivers and userspace discover PHC indices through exported lookup helpers and `/dev/ptpN` devices.

## Risks
Registration mutates missing cycle callbacks to fallback implementations, so driver callback lifetime must outlive the PHC. Error unwind spans many subsystems and must keep queue/xarray/PPS/device ownership balanced. Unregister must wake blocked readers and disable hardware events before freeing driver resources. Freerun checks reject time adjustments and can surprise userspace when physical clocks are not disciplined.

## Test/Build Signals
Signals include class registration log, creation/removal of `/dev/ptpN`, correct PHC index allocation/reuse, successful POSIX `clock_gettime/settime/adjtime`, PPS registration when `info->pps` is set, event delivery through reads, and clean unregister under open file descriptors.
