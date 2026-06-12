# Research: sources/linux/drivers/scsi/csiostor/csio_init.c

## Purpose
`csio_init.c` is the Linux module and PCI binding layer for the Chelsio FCoE driver. It initializes debugfs and FC transport templates, registers the PCI driver, probes/removes adapter functions, allocates the `csio_hw` object and backing pools, maps BAR0, creates firmware/SCSI queues, creates `Scsi_Host` instances for physical and NPIV lnodes, and handles PCI error recovery.

## Important APIs/Data Structures
Key entry points are `csio_init()`, `csio_exit()`, `csio_probe_one()`, `csio_remove_one()`, `csio_shost_init()`, `csio_shost_exit()`, `csio_lnode_alloc()`, `csio_lnodes_exit()`, the lnode request block/unblock helpers, `csio_config_queues()`, and `csio_add_debugfs_mem()`.

Important state includes module-global debugfs root and FC transport templates, per-adapter `struct csio_hw`, per-lnode `struct Scsi_Host`, memory pools for mailboxes and rnodes, the SCSI DMA pool, PCI BAR selection, queue indices in `struct csio_scsi_qset` and `struct csio_mgmtm`, and PCI error handlers in `csio_err_handler`.

## Control Flow
Module load creates debugfs, attaches regular and vport FC transport templates, then registers the PCI driver. Probe rejects non-T5/T6 devices, initializes PCI MMIO/DMA, allocates hardware resources, maps BAR0, initializes workers and hardware, starts firmware, then creates one physical SCSI host per physical port. Each host initializes an lnode, starts FCoE link discovery, and triggers `scsi_scan_host()`.

Queue configuration first sizes per-port CPU queue sets, enables the chosen interrupt mode, allocates forward/FW-event/mgmt/SCSI queues in host memory, creates them in firmware, then requests IRQs. Remove and error paths block SCSI requests, stop hardware under the hardware lock, unblock requests, remove lnodes, free hardware resources, and release PCI regions. PCI error recovery posts hardware state-machine events, disables interrupts, reenables/restores PCI state after reset, and recreates physical lnodes on resume.

## Dependencies
The file depends on Linux PCI, module, DMA, debugfs, SCSI host, and FC transport APIs, plus local `csio_hw`, work-request, interrupt, mailbox, SCSI, lnode, and rnode contracts. It also consumes `t4_pci_id_tbl.h` through Chelsio PCI ID table macros and firmware names from chip headers.

## Integration Points
`csio_isr.c` provides IRQ setup and handlers called by `csio_config_queues()` and teardown. `csio_hw_init()`, `csio_hw_start()`, `csio_hw_stop()`, and `csio_hw_exit()` are common hardware operations declared in `csio_hw.h`. `csio_lnode.c` initializes/starts/stops lnodes. SCSI templates and FC transport functions are external driver contracts referenced here.

## Risks
Probe has many partially initialized states; cleanup order must keep interrupts disabled, workers canceled, lnodes removed, BAR unmapped, and pools destroyed only after users are gone. `csio_hw_start()` returning `-EINVAL` leaves the adapter in debug mode and returns probe success, which is intentional but unusual. Lnode list snapshots allocate arrays sized by `hw->num_lns`; concurrent changes require careful lock usage. Queue setup calls `csio_intr_enable()` before all allocations finish, so failure paths must disable interrupts and release any IRQ vectors consistently.

## Test/Build Signals
Build signals include successful module compilation, FC transport template linkage, PCI ID table generation, and `MODULE_FIRMWARE()` references for T5/T6 firmware. Runtime signals include probe logs, firmware start, per-port SCSI host creation, `scsi_scan_host()` discovery, debugfs directory creation per PCI device, clean hot-remove, successful PCI AER slot reset/resume, and no leaked IRQs, queues, mempools, or SCSI hosts on failure paths.
