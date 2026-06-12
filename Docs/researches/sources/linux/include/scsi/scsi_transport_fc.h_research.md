# Research: sources/linux/include/scsi/scsi_transport_fc.h

## Purpose
`scsi_transport_fc.h` defines the Fibre Channel transport class API and sysfs-visible object model for FC hosts, remote ports, virtual ports, target attributes, statistics, events, BSG, and transport-aware error handling.

## Important APIs/Data Structures
- Enums and constants define FC port types, port states, vport states, classes of service, speeds, target-ID binding, roles, and host event codes.
- `struct fc_vport_identifiers` and `struct fc_vport` describe NPIV/virtual port creation, state, WWNs, roles, symbolic names, and transport-managed devices.
- `struct fc_rport_identifiers` and `struct fc_rport` represent remote FC ports, including WWNs, port ID, roles, dev-loss and fast-fail timers, state flags, BSG queue, and work items.
- `struct fc_starget_attrs`, `struct fc_host_statistics`, `struct fc_fpin_stats`, `struct fc_encryption_info`, and `struct fc_host_attrs` hold target, host, congestion, encryption, and attribute data.
- `struct fc_function_template` is the driver callback and sysfs-visibility template for host/rport/vport operations and BSG.
- Helpers include `fc_remote_port_chkready()`, WWN conversion, `fc_vport_set_state()`, and BSG job-to-host/rport conversion.

## Control Flow
Drivers attach an FC transport template, populate host attributes after host registration, add remote ports as the fabric is discovered, and update/delete them as topology changes. Before I/O, drivers can call `fc_remote_port_chkready()` to return immediate retry, failfast, no-connect, or success based on rport state/roles. Dev-loss and fast-fail work manage blocked ports, while events and FPIN notifications are posted to userspace.

## Dependencies
The header depends on Linux scheduling, BSG library support, unaligned access helpers, SCSI netlink, SCSI host definitions, and core SCSI status values.

## Integration Points
It connects FC low-level drivers and FCoE/libfc users to the SCSI transport class, sysfs, BSG, SCSI target binding, EH timeouts, NPIV vports, and netlink event delivery. `libfcoe.h` uses FC concepts through `libfc` and transport devices.

## Risks
Remote-port state drives I/O retry/fail decisions; incorrect state or role flags can fail valid I/O or hang failed paths. Dev-loss and fast-fail timers require careful workqueue lifetime handling. Sysfs visibility flags must match callbacks. WWN and target-ID binding changes can affect persistent device naming.

## Test/Build Signals
Build signals include FC/FCoE drivers attaching the transport. Runtime signals include host/rport/vport sysfs attributes, remote port add/delete/role change, NPIV create/delete, BSG routing, FPIN/event posting, rport blocking, and FC-specific timeout retry decisions.
