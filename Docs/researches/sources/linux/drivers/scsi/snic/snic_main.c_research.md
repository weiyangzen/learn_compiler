# Research: sources/linux/drivers/scsi/snic/snic_main.c

## Purpose
This is the main PCI/SCSI driver file for `snic`. It registers the PCI driver, owns module parameters, allocates global caches/workqueues, probes/removes adapters, configures PCI/vNIC resources, registers the SCSI host, and starts discovery.

## Important APIs/Data Structures
The file defines `snic_id_table`, module parameters `snic_log_level`, `snic_trace_max_pages`, and `snic_max_qdepth`, `snic_host_template`, the PCI driver, and global `struct snic_global *snic_glob`. Major functions include `snic_probe()`, `snic_remove()`, `snic_cleanup()`, `snic_global_data_init()`, `snic_global_data_cleanup()`, `snic_init_module()`, and `snic_cleanup_module()`.

## Control Flow
Module init creates global state, request slabs, event workqueue, optional debugfs/trace, then registers the PCI driver. Probe allocates a SCSI host, enables PCI, maps BAR0, discovers vNIC resources, initializes devcmd2, opens/initializes/enables the vNIC, reads config, configures MSI-X, allocates queues/interrupts, creates request mempools, sets notification, links the adapter globally, initializes discovery work, enables queues, requests interrupts, exchanges firmware config, registers the SCSI host, marks the adapter online, and starts discovery. Remove marks the adapter offline, stops link events, flushes work, terminates discovery, cleans queues and SCSI commands, deletes targets, removes host/debugfs, and releases PCI/vNIC/global resources.

## Dependencies
The file depends on all local `snic` subsystems: attributes, resources, interrupts, control, IO, SCSI, discovery, vNIC device/queue/interrupt helpers, debugfs, and trace. It also depends on PCI, SCSI host, mempool/slab, DMA, and workqueue APIs.

## Integration Points
`snic_host_template` wires `snic_queuecommand`, abort/device-reset/host-reset handlers, SCSI device init/configure callbacks, queue-depth changes, host sysfs groups, and command-private storage size. The PCI ID table binds Cisco device `0x1137:0x0046`.

## Risks
The source contains duplicated `if (snic->bar0.vaddr)` and duplicated request-IRQ error log lines. Error unwinding calls `snic_del_host()` even in some paths before `snic_add_host()` succeeds, but that helper tolerates a missing workqueue. Probe is highly ordered; moving any step can break dependencies among vNIC resources, interrupts, notification, and firmware exchange.

## Test/Build Signals
Build with and without `CONFIG_SCSI_SNIC_DEBUG_FS` covers conditional paths. Runtime probe signals include successful devcmd2 initialization, vNIC open/init/enable, MSI-X setup, firmware version exchange, SCSI host registration, and discovery. Remove testing should confirm no leaked mempools, IRQs, BAR mappings, debugfs entries, or pending work.
