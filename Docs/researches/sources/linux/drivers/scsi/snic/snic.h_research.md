# Research: sources/linux/drivers/scsi/snic/snic.h

## Purpose
This is the central private header for the Cisco `snic` SCSI NIC driver. It defines driver identity, state flags, request tag conventions, logging macros, interrupt indexes, the main `struct snic`, global state, and cross-file function prototypes.

## Important APIs/Data Structures
Key structures are `struct snic`, holding PCI, SCSI host, vNIC resources, locks, work items, firmware information, queues, interrupts, discovery state, request pools, and statistics, and `struct snic_global`, holding the global adapter list, request caches, event workqueue, and optional debugfs trace state. It also defines `enum snic_state`, MSI-X interrupt indexes, per-command flag bits, and `CMD_*` macros for `scsi_cmnd` private state.

## Control Flow
This header has no standalone execution. It shapes cross-file flow: `snic_main.c` initializes `struct snic`, `snic_scsi.c` manipulates command state through `CMD_STATE/CMD_FLAGS/CMD_SP`, `snic_isr.c` indexes MSI-X vectors, and `snic_disc.c` uses embedded discovery work.

## Dependencies
The header includes SCSI mid-layer headers and local driver headers for discovery, IO, resources, trace, stats, vNIC device, work queue, completion queue, interrupt, stats, and config structures. Some included local headers are outside this work item but required by the declared members.

## Integration Points
All mandatory `snic` C files include this header. It provides SCSI host callbacks, interrupt setup, firmware completion handlers, discovery calls, untagged request management, configuration exchange, state helpers, and descriptor debugging interfaces.

## Risks
`CMD_*` macros assume `scsi_host_template.cmd_size` reserves `struct snic_internal_io_state` in every SCSI command, so template drift would corrupt command-private state. The driver assumes `SNIC_IO_LOCKS` is a power of two for hash masking. Compile coverage of optional trace/debugfs fields depends on `CONFIG_SCSI_SNIC_DEBUG_FS`.

## Test/Build Signals
Build failures here usually expose missing local dependencies or ABI mismatches among `snic` files. Runtime signals include correct state strings in sysfs, stable hashed IO locking, valid MSI-X vector indexing, and no command-private memory corruption under SCSI traffic.
