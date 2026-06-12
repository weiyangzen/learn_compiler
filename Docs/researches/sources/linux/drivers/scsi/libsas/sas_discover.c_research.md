# Research: sources/linux/drivers/scsi/libsas/sas_discover.c

## Purpose

`sas_discover.c` implements libsas domain discovery, revalidation dispatch, device registration/unregistration, suspend/resume discovery events, and discovery work initialization for SAS ports.

## Important APIs/Data Structures

- Initialization and discovery: `sas_init_dev()`, `sas_discover_event()`, `sas_init_disc()`, and internal `sas_discover_domain()`.
- Root-device identification: internal `sas_get_port_device()` reads the received identify/FIS frame from a port PHY and creates the root `struct domain_device`.
- Low-level driver notifications: `sas_notify_lldd_dev_found()` and `sas_notify_lldd_dev_gone()`.
- Device teardown: `sas_free_device()`, `sas_unregister_dev()`, `sas_unregister_domain_devices()`, `sas_destruct_devices()`, and `sas_device_set_phy()`.
- Discovery work state is stored in `struct sas_discovery`, `struct sas_discovery_event`, `struct asd_sas_port`, `struct domain_device`, port device/discovery lists, and pending event bitmaps.

## Control Flow

Discovery events are scheduled through `sas_discover_event()`, which sets a bit in `disc->pending` and queues the matching work item on the discovery workqueue. `sas_init_disc()` binds each discovery event to its worker: domain discovery, revalidation, suspend, and resume.

`sas_discover_domain()` ignores ports that already have a root device, then calls `sas_get_port_device()`. That helper allocates a domain device, snapshots the received frame from a PHY, identifies SATA, SATA port multiplier, SAS end device, edge expander, or fanout expander, allocates the matching remote PHY object, fills SAS addresses and linkrate/pathway state, pins a transport PHY, and links the device into either the discovery list or device list. The domain discovery worker then dispatches to end-device, expander, or SATA discovery and finally probes devices.

`sas_probe_devices()` first promotes discovery-list devices to the domain device list, then probes SATA devices, then calls `sas_rphy_add()` for successfully discovered remote PHYs. Failed probes are handed to the libsas failure path.

Revalidation runs through `sas_revalidate_domain()`. It serializes with ATA EH by checking `SAS_HA_ATA_EH_ACTIVE`, calls expander revalidation for expander roots, then destructs removed devices/ports and probes newly discovered devices. Suspend and resume workers notify low-level drivers and libata, preserve reference counts, and mark PHY/port suspension state.

Unregistration marks removed devices, unlinks remote PHYs, aborts in-flight I/O for gone non-expander devices, moves devices to destroy lists, and later deletes transport objects and releases references.

## Dependencies

This file depends on libsas internal types, SCSI host and EH APIs, SCSI transport SAS remote PHY/port objects, libata integration hooks from `sas_ata.c`, and expander discovery/revalidation hooks from `sas_expander.c`. It also depends on low-level SAS driver callbacks through `struct sas_internal`.

## Integration Points

- Port/PHY event handling queues discovery events that this file services.
- Expander discovery and revalidation are delegated to `sas_discover_root_expander()` and `sas_ex_revalidate_domain()`.
- SATA discovery/probing/suspend/resume uses `sas_ata_init()`, `sas_discover_sata()`, `sas_probe_sata()`, `sas_suspend_sata()`, and `sas_resume_sata()`.
- SCSI transport SAS receives `sas_rphy_add()`, `sas_rphy_unlink()`, `sas_rphy_delete()`, and `sas_port_delete()` calls.
- Low-level drivers receive device-found/device-gone/port-deformed callbacks.

## Risks

- Device lifetime depends on `kref`, `get_device()`/`put_device()`, transport rphy ownership, parent references, and list membership. Incorrect ordering can leak devices or leave dangling transport objects.
- Discovery and teardown lists are shared with revalidation, SATA EH, and hotplug paths; lock coverage around port device lists and PHY lists is critical.
- Directly attached root-device classification depends on received frames and OOB mode. Races with PHY down can abort discovery.
- Revalidation deferral during ATA EH must preserve pending events; otherwise hotplug changes can be lost or processed while libata recovery is active.
- Aborting in-flight commands on removed devices is necessary to avoid long SCSI timeouts but can interact with normal EH paths.

## Test/Build Signals

- Build requires core libsas and, when configured, ATA hooks.
- Runtime signals include root SAS/SATA/expander discovery, remote PHY registration, hot-add/hot-remove, broadcast-change revalidation, suspend/resume, and teardown without leaked devices.
- Useful diagnostics are debug messages for discovery start/end, warnings for disconnected ports or unknown device types, and prompt completion of I/O after device removal.
