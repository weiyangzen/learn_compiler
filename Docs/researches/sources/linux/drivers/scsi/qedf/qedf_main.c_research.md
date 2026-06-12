# Research: sources/linux/drivers/scsi/qedf/qedf_main.c

## Purpose

`qedf_main.c` is the main QEDF FCoE offload driver implementation. It handles module parameters, PCI probe/remove/shutdown, QED common and FCoE protocol startup, libfc/libfcoe integration, link and DCBX updates, FIP VLAN discovery, FLOGI and NPIV/vport setup, interrupt and completion processing, LL2 frame receive/transmit, queue allocation, SCSI error handling, host statistics, devlink/MFW TLVs, and driver recovery.

## Important APIs/Data Structures

- Global QED interface: `const struct qed_fcoe_ops *qed_ops`.
- Module parameters control dev-loss timeout, debug masks, FIP VLAN retries and fallback VLAN, FCoE priority, frame dumping, queue depth, I/O tracing, max LUN, link-down timeout, retry-delay behavior, DCBX wait behavior, QED printk levels, and recovery enablement.
- `qedf_cb_ops` registers callbacks for link, DCBX, bandwidth, recovery, hardware error, and TLV collection.
- `qedf_host_template`, `qedf_lport_template`, `qedf_fc_transport_fn`, and `qedf_fc_vport_transport_fn` integrate with the SCSI FC transport and libfc.
- Queue and interrupt helpers manage status blocks, BDQ, global queues, CQ processing, MSI-X handlers, and per-fastpath work.
- Connection helpers allocate/free SQs, offload/upload FC remote ports, clean up rports, and respond to libfc rport events.

## Control Flow

Module init normalizes debug/prio parameters, creates the I/O work slab cache, obtains QED FCoE ops, initializes debugfs, attaches FC transport templates, creates the global I/O workqueue, and registers the PCI driver. Probe allocates or reuses the libfc host depending on normal versus recovery mode, initializes `qedf_ctx`, creates mempools and workqueues, probes the QED common device, sets FCoE PF parameters, starts slowpath and interrupts, starts the FCoE function, primes BDQ doorbells, derives MAC/WWNN/WWPN, allocates command management, registers the SCSI host, starts LL2, sets up libfcoe/libfc, initializes tracing/sysfs/GRC dump support, marks driver state up, brings link up through QED, and starts fabric login or recovery link-up.

Link flow receives QED link/DCBX callbacks, updates FC link speeds, waits for DCBX unless bypassed, performs FIP VLAN discovery, falls back to the configured VLAN when needed, and calls libfcoe link up/down. If `link_down_tmo` is active, link recovery can send FLOGI and ADISC without fully tearing down sessions.

Completion flow starts in MSI-X/SIMD handlers, checks CQ producer/consumer state, processes FCoE CQEs, and schedules I/O work from the global workqueue. LL2 receive callbacks copy FIP/FCoE frames into work items that are decoded and delivered to libfcoe/libfc.

Remove and recovery flow log off fabric, wait for session upload, stop debugfs/link/LL2/fastpath resources, destroy libfc/SCSI constructs only for non-recovery removal, stop QED FCoE and slowpath, update MFW driver state, unregister devlink, destroy mempools, and optionally reprobe in recovery mode after a QED recovery prolog.

## Dependencies

The file depends on Linux PCI, module, workqueue, interrupt, phylink, VLAN, SCSI host, FC transport, libfc, libfcoe, QED FCoE/LL2/common interfaces, and local qedf headers for context, debug, sysfs, command, and protocol helpers.

## Integration Points

- PCI core calls `qedf_probe()`, `qedf_remove()`, `qedf_shutdown()`, and `qedf_suspend()`.
- QED common and FCoE ops supply hardware probing, slowpath, start/stop, LL2, status blocks, devlink, debug dump, and recovery callbacks.
- libfc/libfcoe call the lport and ELS/CT transmit hooks, rport event handlers, vport handlers, FCoE reset, and host-stat functions.
- SCSI midlayer calls error handlers for abort, target reset, device reset, and host reset.
- Management firmware consumes generic and FCoE protocol TLV data filled from host/link/statistics state.

## Risks

- Probe has many staged resources and error labels; cleanup ordering must stay aligned with allocation order.
- Recovery mode intentionally preserves OS-visible libfc/SCSI objects while reinitializing hardware resources, so mode checks are high risk.
- Link, DCBX, FIP VLAN, and link-down timeout flows are asynchronous and can race with unload or recovery flags.
- BDQ and CQ producer/consumer handling uses MMIO doorbells and DMA-backed queues; ordering and memory barriers are critical.
- Vport teardown and rport cleanup interact with libfc reference lifetimes and can block unload if sessions do not upload.

## Test/Build Signals

- Build success validates integration with QED FCoE ops, libfc/libfcoe, FC transport, and qedf local headers.
- Runtime probe should log the QEDF and firmware versions, create an FC host, start LL2, and begin fabric login.
- Functional signals include FIP VLAN discovery, FLOGI completion, target discovery, SCSI I/O, link down/up recovery, NPIV vport create/destroy, debugfs/sysfs availability, and clean module unload.
- Error-path signals include SCSI abort/reset handling, QED hardware error callbacks, GRC dump scheduling, and recovery remove/probe cycling.
