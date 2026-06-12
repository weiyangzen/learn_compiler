# Research: sources/linux/drivers/scsi/snic/vnic_dev.c

## Purpose
This file implements the vNIC device abstraction used by `snic`. It discovers BAR resources, allocates DMA descriptor rings, initializes and executes devcmd2 firmware commands, manages notify/stats/firmware-info DMA buffers, and wraps common vNIC lifecycle commands.

## Important APIs/Data Structures
Key internal structures are `struct vnic_dev`, `struct vnic_res`, and `struct devcmd2_controller`. Public functions include `svnic_dev_alloc_discover()`, `svnic_dev_unregister()`, `svnic_dev_cmd_init()`, `svnic_dev_cmd()`, `svnic_dev_spec()`, `svnic_dev_stats_dump()`, `svnic_dev_notify_set()`, `svnic_dev_open()`, `svnic_dev_init()`, `svnic_dev_enable_wait()`, `svnic_dev_disable()`, `svnic_dev_link_status()`, and descriptor ring allocation/free helpers.

## Control Flow
Resource discovery validates BAR0 resource header magic/version, walks resource entries, bounds-checks queue/control resources, and records per-type MMIO bases/counts. Devcmd2 setup allocates a WQ and result ring, initializes posted/fetch indexes, posts `CMD_INITIALIZE_DEVCMD2`, and selects `_svnic_dev_cmd2()` as the command backend. Command execution posts a devcmd2 descriptor, rings the posted index with a write barrier, waits for the matching result color, copies read results, and returns firmware error codes or timeouts.

## Dependencies
The file depends on vNIC resource definitions, devcmd command IDs/statuses, vNIC WQ helpers, PCI DMA APIs, MMIO accessors, and kernel delay/slab helpers. `snic_main.c` provides BAR mapping and private driver context.

## Integration Points
`snic_main.c` discovers the vNIC and drives open/init/enable/disable/close. `snic_res.c` reads vNIC config via `svnic_dev_spec()` and allocates resources based on discovered counts. `snic_attrs.c` and `snic_ctl.c` use notify-buffer link status.

## Risks
Only devcmd2 is supported here; no legacy devcmd fallback is implemented despite a `fallback` argument. `_svnic_dev_cmd2()` returns raw firmware error values for result errors while other paths use negative Linux errno values, so callers must tolerate both styles. Notify-buffer readiness depends on checksum stability while firmware updates shared DMA memory.

## Test/Build Signals
Runtime signals include valid BAR resource discovery, devcmd2 initialization, successful open/init/enable/status commands, stats dump/clear, config reads, notify set/unset, and clean DMA buffer release in unregister.
