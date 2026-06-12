# Research: sources/linux/drivers/message/fusion/mptsas.c

## Purpose

This file is the SAS-specific Fusion MPT host driver for LSI/Avago MPT SAS controllers. It binds supported SAS PCI device IDs, registers the driver with the Fusion MPT base layer, exposes a SCSI host through the Linux SCSI midlayer, builds SAS transport-class topology objects, and handles firmware events for SAS discovery, hotplug, expanders, RAID volumes, link status, and broadcast primitives.

## Important APIs/Data Structures

- Module parameters: `mpt_pt_clear`, `max_lun`, and `mpt_loadtime_max_sectors` tune persistency-table clearing, reported LUN range, and host max-sector limits.
- Fusion MPT context IDs: `mptsasDoneCtx`, `mptsasTaskCtx`, `mptsasInternalCtx`, `mptsasMgmtCtx`, and `mptsasDeviceResetCtx` identify callbacks registered with `mpt_register()`.
- The SCSI host template `mptsas_driver_template` wires SAS-specific allocation/configuration callbacks to common SCSI helpers from `mptscsih.c`, including queueing, error handling, queue depth, BIOS geometry, and sysfs host attributes.
- The SAS transport template `mptsas_transport_functions` exposes link-error reads, enclosure/bay lookup, PHY reset, and SMP passthrough through `sas_attach_transport()`.
- Topology state is kept in `ioc->sas_topology`, `ioc->hba_port_info`, `struct mptsas_portinfo`, `struct mptsas_phyinfo`, and `struct mptsas_portinfo_details`; device mapping and RAID visibility are tracked in `ioc->sas_device_info_list`.
- Workqueue event state uses `struct fw_event_work`, `ioc->fw_event_q`, `ioc->fw_event_list`, `ioc->fw_event_lock`, and the delayed-work handler `mptsas_firmware_event_work()`.

## Control Flow

- Module initialization attaches the SAS transport class, registers Fusion MPT completion/task/internal/management callbacks, registers event and reset handlers, then registers `mptsas_driver` with PCI. Exit unregisters PCI, releases the transport, and deregisters all MPT callbacks.
- PCI probe attaches the adapter through the MPT base layer, configures host limits and SAS-specific adapter hooks, allocates/initializes SAS topology and firmware-event state, adds the SCSI host, scans initial SAS topology, and finally enables firmware event handling.
- Initial topology discovery reads SAS IO Unit, PHY, Device, Expander, and Enclosure config pages through `mpt_config()`. `mptsas_probe_hba_phys()`, `mptsas_probe_expanders()`, and `mptsas_probe_devices()` create `sas_phy`, `sas_port`, and `sas_rphy` objects, then add mapped end devices or integrated RAID volumes to the SCSI host.
- SCSI I/O enters `mptsas_qcmd()`, which rejects deleted targets and quiesces I/O during SAS discovery before delegating the actual request-frame construction to `mptscsih_qcmd()`.
- Target and device allocation map SCSI targets back to SAS rphys and firmware IDs. `mptsas_target_alloc()`, `mptsas_sdev_init()`, and `mptsas_sdev_configure()` create `VirtTarget`/`VirtDevice` state, handle hidden RAID physical disks, and update SAS device-component mapping.
- Firmware events are copied into `fw_event_work` objects by `mptsas_event_process()` and later dispatched by `mptsas_firmware_event_work()` to SAS device-status, RAID, IR2, broadcast primitive, expander-status, link-status, and queue-full handlers.
- Removal disables event handling, drains delayed work, removes SAS host transport objects, frees topology/device-component lists, and delegates common SCSI cleanup to `mptscsih_remove()`.

## Dependencies

- Linux kernel facilities: PCI driver registration, modules, DMA-coherent config buffers, delayed workqueues, mutexes/spinlocks, SCSI host/midlayer APIs, SAS transport class, BSG/SMP passthrough, and sysfs-visible SCSI devices.
- Fusion MPT base contracts from `mptbase.h`: `MPT_ADAPTER`, `MPT_SCSI_HOST`, request/reply frame allocation, callback registration, config-page access, reset helpers, RAID config helpers, and adapter state fields.
- Shared SCSI implementation from `mptscsih.h`/`mptscsih.c`: queuecommand, completion, error handling, task management, RAID helper lookups, device teardown, queue-depth changes, host attributes, and IOC reset processing.
- LSI MPI SAS/config/RAID structures and constants are consumed through headers included by the Fusion MPT base layer.

## Integration Points

- PCI IDs cover SAS1064, SAS1068, SAS1064E, SAS1068E, SAS1078, and SAS1068_820XELP controllers.
- Linux SCSI midlayer integration is through `mptsas_driver_template`; most steady-state I/O and error handling reuses the exported common `mptscsih_*` routines.
- Linux SAS transport integration is through `sas_attach_transport()`, `sas_phy_alloc()`, `sas_port_alloc()`, `sas_rphy_add()`, `sas_remove_host()`, and the BSG SMP handler.
- Firmware event integration depends on MPT event registration and MPI event payloads for device status, expander status, link status, queue full, broadcast primitives, and RAID status.
- Integrated RAID support bridges firmware RAID pages, hidden physical disk detection, `MPTSAS_RAID_CHANNEL`, SCSI device reprobe, and volume add/delete paths.

## Risks

- SAS topology state is shared between event work, SCSI target callbacks, and reset/remove paths. Incorrect locking around `sas_topology_mutex`, `sas_device_info_mutex`, or `fw_event_lock` can corrupt lists or leave transport objects with stale pointers.
- Hotplug behavior depends on firmware config-page accuracy. The code has explicit retry, not-responding, and RAID0/dual-path fallback paths, which indicates fragile firmware/topology edge cases.
- Event lifetime is manual: delayed-work items carry a `users` count and are freed under `fw_event_lock`. Cancellation, reset, and remove races are high-risk.
- `mptsas_find_portinfo_by_sas_address()` documents a held-lock expectation for one helper but also takes the mutex internally in the implementation, so callers must be audited carefully when changing topology lookup behavior.
- SMP passthrough supports only single-segment request and reply payloads; multi-segment BSG jobs are rejected.
- Target reset scheduling maintains a separate pending reset list, and reset completion can issue follow-up resets. Bugs here can either lose device resets or reset targets repeatedly.

## Test/Build Signals

- Build signal: successful compilation requires the Fusion MPT base objects, SCSI core, and SAS transport APIs; this file registers as a PCI driver named `mptsas`.
- Probe signal: logs should show the Fusion MPT SAS driver version, SCSI host registration, HBA PHY discovery, expander additions, end-device additions, and RAID volume attachment when firmware reports active volumes.
- Runtime signal: SAS transport sysfs should expose phys, ports, rphys, link rates, enclosure/bay identifiers, and SMP passthrough where supported.
- Hotplug signal: device add/remove, expander add/remove, link status, queue-full, broadcast primitive, and RAID events should be observable through SCSI device changes and driver logs.
- Reset/removal signal: IOC reset should quiesce and later re-enable firmware events; module removal should drain firmware work, remove SAS transport objects, and invoke common SCSI cleanup without list warnings.
