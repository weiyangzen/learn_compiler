# Research: sources/linux/drivers/scsi/scsi_transport_sas.c

## Purpose

`scsi_transport_sas.c` implements the common Serial Attached SCSI transport class. It models SAS topology in the Linux device hierarchy and exposes SAS hosts, PHYs, ports, remote PHYs, end devices, and expanders through transport containers and sysfs attributes. It also supports SMP passthrough through BSG queues and provides exported lifecycle helpers used by SAS host drivers.

## Important APIs and Data Structures

- `struct sas_host_attrs` is per-host transport private data. It tracks the `rphy_list`, a host mutex, optional host BSG queue, and counters for target, expander, and port ids.
- Topology objects are `struct sas_phy`, `struct sas_port`, `struct sas_rphy`, `struct sas_end_device`, and `struct sas_expander_device`.
- Transport classes include `sas_host_class`, `sas_phy_class`, `sas_port_class`, `sas_rphy_class`, `sas_end_dev_class`, and `sas_expander_class`.
- Attribute helpers convert SAS enums and bitfields to strings for device type, protocols, and link rates. Attribute macros generate show/store handlers for PHY, port, rphy, end-device, and expander fields.
- Public host/topology APIs include `sas_remove_children()`, `sas_remove_host()`, `sas_phy_alloc()`, `sas_phy_add()`, `sas_phy_free()`, `sas_phy_delete()`, `sas_port_alloc()`, `sas_port_alloc_num()`, `sas_port_add()`, `sas_port_delete()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_end_device_alloc()`, `sas_expander_alloc()`, `sas_rphy_add()`, `sas_rphy_remove()`, `sas_rphy_delete()`, and `sas_rphy_unlink()`.
- Device-type predicates include `scsi_is_sas_phy()`, `scsi_is_sas_port()`, and `scsi_is_sas_rphy()`.
- End-device helpers include `sas_get_address()`, `sas_tlr_supported()`, `sas_enable_tlr()`, `sas_disable_tlr()`, `sas_is_tlr_enabled()`, `sas_ata_ncq_prio_supported()`, and `sas_read_port_mode_page()`.
- Transport template setup and teardown are exposed as `sas_attach_transport()` and `sas_release_transport()`.

## Control Flow

Module initialization registers all SAS transport classes. A low-level driver calls `sas_attach_transport()` with a `struct sas_function_template`; the function allocates `struct sas_internal`, sets `user_scan`, registers all transport containers, records callback support, and builds per-container attribute arrays based on mandatory and optional function pointers. `sas_release_transport()` unregisters the containers and frees this internal state.

Host setup runs through `sas_host_setup()` when a SCSI host binds to the SAS transport. It initializes per-host topology lists, locks, id counters, and host BSG support if an SMP handler is available. Host removal removes the host BSG queue.

PHY lifecycle starts with `sas_phy_alloc()`, which allocates a PHY under either a host or expander, sets its name, parent reference, default enabled state, and transport setup. `sas_phy_add()` publishes the device and transport state. `sas_phy_delete()` requires the PHY not to be in a port, removes transport/device state, destroys transport setup, and drops the reference.

Ports aggregate one or more PHYs. `sas_port_alloc()` creates an empty port under a host or expander; `sas_port_alloc_num()` allocates an id from host or expander counters. `sas_port_add()` publishes the empty port. `sas_port_add_phy()` creates bidirectional sysfs links between port and PHY, adds the PHY to the port list, and increments `num_phys`; `sas_port_delete_phy()` reverses this. `sas_port_delete()` first deletes any attached remote PHY, unlinks all PHYs, removes optional backlinks, and tears down the port device.

Remote PHY lifecycle represents devices found behind ports. `sas_end_device_alloc()` and `sas_expander_alloc()` allocate different concrete objects and initialize the embedded `sas_rphy`. `sas_rphy_add()` links the rphy to its parent port, publishes it, initializes BSG support, adds it to the host `rphy_list`, assigns SCSI target ids for end devices that speak SSP/STP/SATA, and scans for targets. `sas_rphy_remove()` removes SCSI targets for end devices or recursively removes children for expanders, unlinks the port, removes BSG, and deletes the device. `sas_rphy_delete()` combines remove and free.

Manual scan uses `sas_user_scan()`. Channel 0 scans known SAS end-device rphys from `rphy_list`; wildcard scans channel 0 and then delegates remaining channels to `scsi_scan_host_selected()`.

## Dependencies

This file depends on the SCSI core, Linux device model, transport class infrastructure, BSG, block queues, DMA mapping helpers, and SAS-specific headers (`scsi_transport_sas.h` and `scsi_sas_internal.h`). Behavior depends on callbacks in `struct sas_function_template`, especially `smp_handler`, PHY setup/release, PHY reset, PHY enable, PHY speed setting, and optional enclosure/bay queries.

## Integration Points

- SAS host drivers attach through `sas_attach_transport()` and then create host, PHY, port, and rphy objects with the exported helpers.
- SCSI scanning is integrated through automatic `scsi_scan_target()` in `sas_rphy_add()` and manual scans through `sas_user_scan()`.
- BSG queues expose SMP requests at the host and rphy level when the low-level driver supplies `smp_handler()`.
- Sysfs exports topology and management state: PHY link rates, addresses, protocol masks, error counters, reset controls, port membership, rphy identity, end-device timers/TLR state, and expander identity.
- Device hierarchy and sysfs links encode SAS topology: hosts and expanders own PHYs/ports, ports own rphys, and ports link back to their member PHYs.

## Risks

- Topology removal order is strict. Ports must release PHY membership before PHY deletion, and expanders must recursively remove children before the rphy is deleted.
- Several paths use `BUG_ON()` for invariant violations, such as deleting a PHY still attached to a port or freeing a port with PHYs. Driver misuse can therefore panic the kernel.
- `sas_port_alloc_num()` uses simple counters rather than reusable ids. Long-lived dynamic topology changes can leave monotonically increasing identifiers.
- BSG initialization failure is logged but often non-fatal, so management functionality can be missing while topology still appears.
- The parent/child pointer assumptions in naming and release paths rely on valid host/port/rphy hierarchy. Incorrect parentage from a low-level driver can break release logic.
- Attribute arrays are built conditionally from callbacks. Missing callbacks intentionally make controls read-only or absent; adding attributes must preserve these capability checks.

## Test and Build Signals

- Build coverage should enable the SAS transport class and at least one SAS low-level driver that calls `sas_attach_transport()`.
- Runtime signals include successful SAS transport class registration, host setup, visible `sas_host`, `sas_phy`, `sas_port`, and `sas_rphy` sysfs objects, and correct BSG queue creation when SMP support exists.
- Topology tests should allocate/add/delete PHYs, ports, end-device rphys, and expander rphys; add and remove PHYs from wide ports; and remove children recursively.
- Scan tests should cover initial scanning from `sas_rphy_add()` and manual wildcard/channel scans through the transport template.
- Management tests should exercise PHY enable/reset and link-rate setters where callbacks exist, as well as read-only behavior when callbacks are absent.
- Error-path tests should cover BSG setup failure, duplicate rphy on a port, and removal of expanders with nested children.
