# Research: sources/linux/drivers/scsi/libfc/fc_npiv.c

## Purpose

`fc_npiv.c` provides NPIV helper functions for libfc virtual N_Port support. It creates VN_Port lports under a physical N_Port, looks up vports by fabric ID, and propagates parent link/fabric capability changes to all virtual ports.

## Important APIs/data structures

- `libfc_vport_create()` allocates a new libfc host/lport for a `struct fc_vport`, links it to the parent N_Port's `vports` list, and stores the lport in `vport->dd_data`.
- `fc_vport_id_lookup()` returns the parent N_Port or matching VN_Port for a given FC_ID, with special handling for `FC_FID_FLOGI` in point-to-point mode.
- `fc_vport_setlink()` updates a single VN_Port link state relative to its parent.
- `fc_vports_linkchange()` iterates all child vports during parent lport state changes.
- Nested lock classes distinguish normal lport locking from VN_Port `lp_mutex` locking when both parent and child locks are held.

## Control flow

Creation starts from an FC transport `fc_vport`: the parent `Scsi_Host` is converted to its `fc_lport`, a new host/lport is allocated through `libfc_host_alloc()`, the vport backpointer is set, and the child is appended to `n_port->vports` under the parent `lp_mutex`. Lookup first compares the parent port ID, then handles FLOGI, then scans children under the parent lock.

Link propagation uses `__fc_vport_setlink()` with both parent and VN_Port mutexes held. If the VN_Port is disabled, it is left alone. If the parent is ready and NPIV is enabled, the vport state becomes initializing and `__fc_linkup()` starts its login. If the parent is ready but NPIV is unsupported, the vport state becomes `FC_VPORT_NO_FABRIC_SUPP` and the VN_Port is linked down. For any non-ready parent state, children are marked linkdown and reset through `__fc_linkdown()`.

## Dependencies

The file depends on SCSI FC transport vport APIs, libfc host allocation and link helpers, lport state definitions, kernel lists, and mutex/lockdep nested locking. It includes only `<scsi/libfc.h>` and Linux export support.

## Integration points

`fc_lport.c` calls `fc_vports_linkchange()` when entering ready, reset, disabled, or LOGO-related states. Transport or low-level driver code can use `libfc_vport_create()` when provisioning NPIV vports and `fc_vport_setlink()` for individual updates. Receive-side routing can use `fc_vport_id_lookup()` to map a destination ID to the correct lport.

## Risks

Parent and child lport locks must be taken in the documented nested order to satisfy lockdep and avoid deadlocks. Link propagation deliberately skips disabled vports; callers must transition disabled vports explicitly. Parent readiness is not enough for child login if `npiv_enabled` is false, so tests must cover fabrics that reject NPIV. List iteration assumes the parent `vports` list is protected by the parent `lp_mutex`.

## Test/build signals

Build signals include exported NPIV helper symbols resolving against libfc and FC transport vport APIs. Runtime signals include vport creation populating `vport->dd_data`, parent-ready with NPIV causing VN_Port login, parent-ready without NPIV producing `FC_VPORT_NO_FABRIC_SUPP`, parent reset/linkdown moving children to `FC_VPORT_LINKDOWN`, and lookup returning the expected parent or child lport for fabric IDs.
