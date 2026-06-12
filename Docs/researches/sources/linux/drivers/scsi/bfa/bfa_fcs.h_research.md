# Research: sources/linux/drivers/scsi/bfa/bfa_fcs.h

## Purpose
Defines the FCS control-plane object model for the bfa Fibre Channel driver. It declares fabric, logical port, vport, rport, initiator nexus, management service, FDMI, name-server, state-change-notification, and driver callback interfaces shared across FCS source files.

## Important APIs/Data Structures
Major structures include `struct bfa_fcs_s`, `struct bfa_fcs_fabric_s`, `struct bfa_fcs_lport_s`, `struct bfa_fcs_vport_s`, `struct bfa_fcs_rport_s`, `struct bfa_fcs_itnim_s`, `struct bfa_fcs_lport_ns_s`, `struct bfa_fcs_lport_scn_s`, `struct bfa_fcs_lport_ms_s`, `struct bfa_fcs_lport_fdmi_s`, and FDMI attribute blocks. Important enums define fabric, lport, vport, rport, rport-feature, name-server, SCN, MS/FDMI, and FCS ITN state-machine events. Public prototypes cover attach/init/stop/exit, fabric link and UF handling, lport/vport/rport lookup and lifecycle, FCS ITN attributes/stats/lifecycle, FDMI/MS/NS/SCN services, and bfad callback hooks.

## Control Flow
The header establishes the hierarchy used by implementation files: `bfa_fcs_s` owns one base `bfa_fcs_fabric_s`; each fabric owns a base lport and vport queue; each lport owns an rport queue and topology-specific service state; each rport owns FC-4 role objects including `bfa_fcs_itnim_s` for initiator mode. Event enums drive the state-machine functions implemented in companion C files. Inline helpers expose WWNs, FCIDs, fabric names, driver ports, HAL rports, and ITN-related properties without duplicating object traversal.

## Dependencies
Includes `bfa_cs.h`, `bfa_defs.h`, `bfa_defs_fcs.h`, `bfa_modules.h`, and `bfa_fc.h`. The declarations depend on BFA timers, wait counters, FCXP exchanges, Fibre Channel frame/header types, BFA rport and lport definitions, bfad driver peer types, WWN types, FC class/speed constants, and BFA status/stat structures.

## Integration Points
`bfa_fcs.c` implements the main fabric and FCS APIs declared here. Other FCS files implement lport, vport, rport, NS, SCN, MS, FDMI, and FCPIM routines against the same structures. `bfa_fcpim.c` reaches FCS lookup helpers for LUN masking, while `bfa_fcs_fcpim.c` bridges `struct bfa_fcs_itnim_s` to `struct bfa_itnim_s` from the low-level FCPIM layer. The bfad driver implements allocation, online/offline, and vendor event callbacks declared at the end of the header.

## Risks
This header is a broad cross-module ABI inside the driver, so structure layout, event IDs, and callback signatures have wide blast radius. Comments warn that trace-related enum values should only be appended to avoid versioning issues with trace utilities. Several macros assume non-null nested objects and valid fabric/lport/rport relationships. State enum names and role bits must remain aligned with management ABI definitions and companion state-machine tables.

## Test/Build Signals
Compilation of all bfa FCS objects is the primary signal that declarations remain consistent. Additional coverage should validate state-to-attribute mappings, lport/vport/rport lookup APIs, initiator nexus attr/stat access, FDMI attribute population, driver callback implementations, and trace enum compatibility when adding new FCS modules or events.
