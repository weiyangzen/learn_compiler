# Research: sources/linux/drivers/scsi/fnic/fnic_fdls.h

## Purpose

`fnic_fdls.h` defines the fnic fabric discovery and login services contract shared between FDLS logic, FCS frame handling, SCSI integration, FIP support, and remote-port management.

## Important APIs/Data Structures

- OXID helpers (`FNIC_OXID_POOL_SZ`, `FNIC_OXID_ENCODE()`, `FNIC_FRAME_TYPE()`, `FNIC_OXID_IDX()`) encode exchange IDs with frame-type bits and a 512-entry pool index.
- `enum fnic_fdls_state_e` describes fabric login/discovery states from init/linkdown through FLOGI, PLOGI, registrations, SCR, GPN_FT, and target discovery.
- `struct fnic_fdls_fabric_s` stores fabric state, tport list, retry/FDMI timers, retry counters, and flags.
- `struct fnic_fdls_fip_s` stores FIP state and FLOGI retry count.
- `enum fdls_tgt_state_e` and `struct fnic_tport_s` model discovered target ports, including FCID, WWPN/WWNN, timers, retry counters, rport pointer, in-flight I/O count, and payload/timeouts used by SCSI commands.
- `struct fnic_oxid_pool_s` tracks allocation/reclaim bitmaps and delayed work for OXID release.
- `enum fnic_iport_state_e` and `struct fnic_iport_s` describe local port state, identities, FIP/FCoE MACs, timing parameters, tport lists, frame pools, and discovery state.
- `struct rport_dd_data_s` is the FC transport device-data bridge back to fnic iport/tport objects.

## Control Flow

The header documents the discovery sequence: VLAN discovery, FCF solicitation/selection, FLOGI, keepalive, DNS PLOGI/SCR/GPN_FT/RFT_ID/RFF_ID, optional FDMI, and per-target PLOGI/PRLI/ADISC/LOGO flows. State macros write/read fabric and tport states directly. Function prototypes expose the state machine entry points for init, link up/down, frame receive, FIP receive, frame send, target add/remove, timers, OXID reclamation, and SCSI-facing exchange reset.

## Dependencies

It includes `fnic_stats.h` and `fdls_fc.h`, and it assumes Linux list, timer, delayed work, bitmap, atomic, completion, and FC transport types are available through included fnic/kernel headers. It also declares functions implemented in the FCS, SCSI, and FDLS/FIP source files.

## Integration Points

`fnic_fcs.c` initializes `struct fnic_iport_s`, reacts to link changes, sends frames, and maps `fnic_tport_s` objects to FC remote ports. `fnic_scsi.c` reads tport state, retry flags, payload size, and timeouts when queueing commands and resets. `fnic_main.c` fills iport identity, timeout, speed, service parameter, and timer fields during probe.

## Risks

The state macros perform raw assignment without locking; callers must hold the appropriate fnic lock. Many tport fields are shared across FDLS, transport callbacks, and SCSI I/O paths, making lifetime and deletion flags critical. OXID encoding reserves only nine index bits, so frame-type constants and masks must stay consistent. Timer deletion flags signal concurrent timer teardown and need disciplined use to avoid use-after-free in tports/fabric state.

## Test/Build Signals

Compile coverage should catch prototype drift across FDLS/FCS/SCSI files. Runtime signals include successful fabric discovery, retries after timeout, OXID allocation/reclaim stability, tport transitions to READY/OFFLINE, and correct FC transport `dd_data` linkage for SCSI command routing.
