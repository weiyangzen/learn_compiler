# Research: sources/linux/drivers/scsi/fnic/fnic_main.c

## Purpose

`fnic_main.c` is the module, PCI, SCSI host, FC transport, resource lifecycle, and adapter probe/remove hub for the fnic driver. It creates global caches/workqueues, registers the PCI driver, initializes each adapter, registers SCSI/FC transport objects, and tears everything down on remove or module exit.

## Important APIs/Data Structures

- Module parameters include `fnic_log_level`, `fnic_fdmi_support`, `fnic_tgt_id_binding`, `io_completions`, trace page counts, `fnic_max_qdepth`, and `pc_rscn_handling_feature_flag`.
- `fnic_host_template` wires SCSI entry points: queuecommand, abort, device reset, host reset, queue depth, device init, host attributes, and blk-mq queue mapping.
- `fnic_fc_functions` exposes FC transport operations and attributes, including host speed/state/stat callbacks, LIP, rport dev-loss timeout, terminate-rport I/O, and per-rport private-data size.
- `fnic_probe()` performs per-PCI-device initialization.
- `fnic_remove()` reverses probe and unloads SCSI/FCS/vNIC state.
- `fnic_init_module()` creates debugfs, trace buffers, slabs, workqueues, FC transport, and registers the PCI driver.
- `fnic_cleanup_module()` unregisters PCI, destroys workqueues/caches, releases transport/debugfs/trace resources, and destroys the IDA.

## Control Flow

Module init initializes diagnostics first, then allocates SGL, I/O request, FDLS frame, frame element, and receive-frame slab caches. It creates ordered event/FIP workqueues and an optional reset workqueue for PC RSCN handling. It attaches to the FC transport and registers the PCI driver.

Probe allocates `struct fnic`, assigns an ID, discovers a model description, enables PCI resources, sets DMA mask, maps BAR0, registers and opens the vNIC device, reads MAC/configuration, allocates a SCSI host for initiator role, selects interrupt mode, allocates vNIC queues/CQs/intr controls, initializes locks and mempools, configures FIP/non-FIP receive filters, sets NIC VLAN stripping, registers notification area, fills RQ buffers, initializes iport identity/timeouts/service parameters, initializes work items/lists/OXID reclaim work, enables queues/device, requests interrupts, starts notification timer when needed, initializes FDLS, registers the SCSI host, creates stats debugfs, unmasks interrupts, and adds the adapter to the global list.

Remove blocks new receive/link events, flushes event work, runs SCSI unload and FDLS/target cleanup, deletes timers, removes stats debugfs, disables/masks/drains queues through `fnic_cleanup()`, removes list membership, frees queued RX/TX frames, tears down notification/IRQs/resources/vNIC/PCI mappings, removes SCSI host state, and frees the fnic object.

## Dependencies

This file depends on PCI, DMA, SCSI midlayer, FC transport, blk-mq mapping, vNIC device/resource/interrupt APIs, debugfs/trace helpers, FCS functions, SCSI error handlers, FDLS/FIP functions, and the PCI subsystem-description helper.

## Integration Points

It is the integration point for all other listed files: debugfs setup/removal, interrupt mode/IRQ handlers, vNIC resource allocation, FCS queues/work, SCSI command handling, stats structures, and PCI subsystem names. It provides module-level globals consumed by FCS and ISR paths (`fnic_event_queue`, `fnic_fip_queue`, reset workqueue/list, and `io_completions`).

## Risks

Probe has many allocation and hardware-init stages; error labels must stay in strict reverse order to avoid leaks or freeing uninitialized resources. MSI-X vector reduction affects SCSI `nr_hw_queues`, copy-WQ tables, and CQ indexes. Workqueue/timer teardown must prevent new frame/link processing before memory pools are destroyed. Module cleanup destroys several caches but does not mirror every cache in a visibly adjacent order, so cache lifecycle changes require care. Per-host `io_req_table` allocation happens after interrupt/resource setup but before SCSI host exposure; failures must release all allocated tables.

## Test/Build Signals

Build signals include successful module compilation with SCSI FC transport and PCI support. Runtime signals include probe success, correct sysfs FC host attributes, debugfs stats presence, interrupts unmasked only after initialization, successful SCSI host add/remove, clean probe-failure unwinding at injected failure points, and clean module unload with no pending work/timers or mempool leaks.
