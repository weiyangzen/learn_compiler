# Research: sources/linux/drivers/tty/hvc/hvcs.c

## Purpose
This file implements the IBM Hypervisor Virtual Console Server tty driver. It lets a Linux partition connect to partner virtual terminals on other logical partitions through firmware vty-server adapters.

## Important APIs/data structures
`struct hvcs_struct` owns a tty port, locks, stable tty index, todo flags, output buffer, partner connection metadata, VIO device pointer, and removal completion. Global state includes the `hvcs_structs` list, tty driver, index freelist, partner-info page buffer, and `khvcsd` kthread. `hvcs_ops` defines tty operations, and the VIO driver matches `serial-server`/`hvterm2`.

## Control flow
Module init registers the VIO driver. Probe lazily initializes the tty driver and kthread, allocates the lowest free index, fetches partner info, and adds the server to the global list. Tty install resolves the `hvcs_struct`, connects to a partner vty through firmware, requests/enables IRQs, and installs the port. Open schedules reads. IRQs disable VIO interrupts, mark read work, and wake `khvcsd`. The kthread loops over all devices, pushes pending writes, reads available chars into tty flip buffers, and re-enables interrupts when no data was read. Close disables interrupts, waits for buffered output, frees IRQs, and leaves the firmware connection for explicit or lifetime cleanup.

## Dependencies
It depends on PowerPC hypervisor console/server calls, VIO bus APIs, tty core, kthreads, sysfs driver/device attributes, interrupts, completions, and module parameters.

## Integration points
It exposes `/dev/hvcs*` ttys and sysfs attributes for partner vtys, partner location codes, current vty, vterm state, index, and driver rescan. Firmware partner management uses `hvcs_get_partner_info()`, `hvcs_register_connection()`, and `hvcs_free_connection()`.

## Risks
The driver has complex lifetime handling across hotplug removal, tty references, IRQ disable/free, and kthread traversal. Partner info can change without firmware notification, so stale metadata is possible until sysfs rescan. The write path promises `write_room()` bytes by buffering them, so buffer accounting must remain exact.

## Test/build signals
Runtime signals include VIO probe logs, `/dev/hvcs*` nodes, working sysfs attributes, successful partner connection or `-EBUSY` when the target is occupied, IRQ-driven input, `khvcsd` activity, and clean module unload with kthread stop and tty unregister.
