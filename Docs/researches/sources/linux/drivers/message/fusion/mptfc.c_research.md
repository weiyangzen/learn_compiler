# Research: sources/linux/drivers/message/fusion/mptfc.c

## Purpose

`mptfc.c` implements the Fusion MPT Fibre Channel SCSI host driver. It attaches supported LSI/Brocade FC PCI devices through the MPT base, registers a SCSI host and FC transport, discovers FC remote ports from firmware configuration pages, maps rports to SCSI targets/LUNs, routes SCSI queue and error-handler operations to shared `mptscsih` helpers, and handles FC rescan/link/reset events through an ordered workqueue.

## Important APIs and Data Structures

- `mptfc_driver_template` defines SCSI host operations: queuecommand, target allocation/destruction, sdev init/configure/destroy, queue-depth changes, FC-aware timeout handling, abort/device-reset/bus-reset/host-reset, BIOS params, queue limits, and host attributes.
- `mptfc_pci_table` lists supported FC device ids.
- `mptfc_transport_functions` enables FC transport attributes and provides `mptfc_set_rport_loss_tmo()`.
- Callback context ids `mptfcDoneCtx`, `mptfcTaskCtx`, and `mptfcInternalCtx` register shared SCSI completion handlers from `mptscsih`.
- `struct mptfc_rport_info`, defined in `mptbase.h`, stores list linkage, `fc_rport`, `scsi_target`, normalized `FCDevicePage0_t`, and registration/missing flags.
- `mptfc_GetFcPortPage0()` and `mptfc_GetFcDevPage0()` read firmware config pages and normalize multi-byte fields.
- `mptfc_register_dev()` creates or updates FC rports and attaches driver-private rport info.
- `mptfc_rescan_devices()`, `mptfc_setup_reset()`, and `mptfc_link_status_change()` are workqueue actions for topology and link changes.

## Control Flow

Initialization attaches the FC transport template, registers MPT SCSI completion callbacks, registers event/reset handlers, and registers the PCI driver. Probe first calls `mpt_attach()` to create the base IOC, installs callback contexts into the adapter, checks operational/active state and initiator capability, allocates a SCSI host, sizes SGE capacity, creates the SCSI lookup table, adds the host, creates the ordered FC workqueue, reads FC port pages, applies FC Port Page 1 defaults, and queues a synchronous initial rescan.

Remote-port discovery reads FC Device Page 0 entries by repeatedly requesting config pages, storing normalized page data, sorting by current bus/target id, and invoking `mptfc_register_dev()`. Registration filters unusable, non-target, or invalid PLOGI/PRLI entries, matches existing rports by WWPN, updates `VirtTarget` mappings when already present, calls `fc_remote_port_add()`, assigns `dev_loss_tmo`, stores `mptfc_rport_info` in `rport->dd_data`, and announces target/initiator roles.

SCSI target allocation creates a `VirtTarget` and maps it from the rport's page 0 data. SCSI device initialization creates a `VirtDevice`, links it to the target, records the LUN, and marks queueing support. Queuecommand rejects missing target data or unready rports before delegating to `mptscsih_qcmd()`.

Error handling blocks or retries through FC transport readiness checks before calling shared SCSI abort/device-reset/bus-reset helpers. Bus reset blocks every registered rport on the same channel first.

Event handling routes FC rescan events to `mptfc_rescan_devices()` and link-status events to `mptfc_link_status_change()`. IOC setup reset deletes registered rports and marks targets deleted; post reset reapplies FC Page 1 defaults and queues a rescan.

Removal destroys the workqueue, removes FC host exposure, frees all rport info records, frees cached FC Port Page 1 DMA pages, removes the SCSI host, and delegates shared cleanup to `mptscsih_remove()`.

## Dependencies

The driver depends on Linux PCI, SCSI core, FC transport, workqueues, sorting, DMA allocation, and shared MPT SCSI helpers declared in `mptscsih.h`. It depends on MPT base APIs for attach/detach through `mptscsih_remove`, callback/event/reset registration, config-page access, and adapter fields. Firmware contract dependencies include FC Port Page 0/1 and FC Device Page 0 layouts.

## Integration Points

- MPT base owns adapter creation, frame pools, config-page submission, reset/event fanout, and callback dispatch.
- `mptscsih` supplies the actual SCSI IO completion, queueing, error-recovery, host-reset, sdev configure/destroy, and teardown logic.
- Linux FC transport owns rport lifecycle, FC host attributes, dev-loss timeout, role changes, and rport readiness checks.
- SCSI mid-layer consumes `VirtTarget` and `VirtDevice` hostdata set here.
- `mptctl.c` can observe targets through the shared `ioc->sh` and `VirtDevice` structures.

## Risks

- FC topology changes are asynchronous; rport list flags must be kept consistent across rescan, reset setup, post reset, and removal.
- `rport->dd_data` is assumed to hold a `struct mptfc_rport_info *`; null or stale data leads to immediate command retry or mapping failures.
- Config-page polling in `mptfc_GetFcPortPage0()` can wait up to many seconds for firmware discovery; probe and rescan behavior depends on firmware responsiveness.
- The SGE table-size calculation is coupled to IOC request size, SGE size, address width, and max chain depth.
- Workqueue destruction must race safely with event/reset paths; the code clears `fc_rescan_work_q` under a spinlock before destroying it.
- Snapshot anomalies include duplicated `return rtn;` and duplicated `else if` text, relevant to parser/build research.

## Test and Build Signals

- Build requires FC transport and SCSI support plus the shared Fusion MPT SCSI helper code.
- Probe smoke tests should show successful `mpt_attach()`, `scsi_add_host()`, FC transport attachment, FC Port Page reads, Page 1 default writes, and initial rport discovery.
- Runtime signals include FC host attributes populated with WWNN/WWPN/port id/speed, rports appearing and disappearing on rescan events, and SCSI LUN discovery below rports.
- Error-recovery tests should exercise abort, device reset, bus reset, rport unready states, and IOC reset setup/post phases.
