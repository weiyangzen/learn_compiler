# Research: sources/linux/include/scsi/libfc.h

## Purpose
`libfc.h` is the central libfc interface header. It defines local-port, remote-port, discovery, exchange/sequence, FCP I/O, FC-4 provider, statistics, and low-level-driver callback contracts for Fibre Channel transports.

## Important APIs/Data Structures
State enums include `fc_lport_state`, `fc_rport_state`, discovery events, remote-port events, and local-port notifier events. Major structures include `fc_rport_priv`, `fc_rport_libfc_priv`, `fc_disc_port`, `fc_stats`, `fc_fcp_pkt`, `libfc_cmd_priv`, `fc_seq`, `fc_exch`, `libfc_function_template`, `fc_disc`, `fc_lport`, and `fc4_prov`.

The `libfc_function_template` is the low-level driver callback table for frame send, ELS/CT send, DDP setup/done/target, LESB retrieval, exchange manager reset, local port ID assignment, remote-port events, FCP command send/cleanup/abort, and discovery start/stop. Public APIs cover local port lifecycle/link events/config/reset/receive, remote port lookup/create/login/logoff, discovery setup, FCP init/destroy, SCSI queue/error handlers, ELS/CT send and header fill, exchange manager operations, sequence send/abort/done, FC-4 provider registration, and host stats.

## Control Flow
Low-level drivers allocate an `fc_lport`, fill the function template, configure the local port, and signal link up/down. Local-port login moves through FLOGI, name server, FDMI, SCR, READY, LOGO, and reset states. Discovery finds remote ports, and remote-port state machines perform PLOGI/PRLI/RTV before reporting READY or failure.

FCP I/O wraps each `scsi_cmnd` in an `fc_fcp_pkt`, sends an FCP command through an exchange/sequence, handles data/response, and uses timers/recovery sequences for abort or retry. The exchange manager allocates XIDs, sends frames, assigns responses to sequences, times out exchanges, and releases resources when complete.

## Dependencies
The header depends on Linux timers, interface/per-CPU/refcount primitives, SCSI transport FC, BSG FC, FC protocol headers (`fc_fcp.h`, `fc_ns.h`, `fc_ms.h`, `fc_els.h`, `fc_gs.h`), and `fc_frame.h`.

## Integration Points
Libfc sits between low-level FC/FCoE drivers and the SCSI midlayer. It integrates with `fc_frame` for packet transport, `fc_fcp` for SCSI payloads, FC ELS/CT/name-server/management-service protocols, remote-port objects from the FC transport class, and per-driver offloads such as DDP, CRC, LRO, NPIV, and FCoE LESB reporting.

## Risks
The header exposes many state machines and lock-sensitive objects. Risks include reference leaks in `fc_rport_priv`/`fc_fcp_pkt`/`fc_exch`, exchange timeout races, wrong local/remote port state transitions, DDP cleanup mismatches, and low-level drivers omitting required `frame_send`. Error code `FC_EX_INV_LOGIN` and `FC_EX_SEQ_ERR` share the value `6`, so diagnostics must use context.

## Test/Build Signals
Build signals include low-level drivers satisfying required callbacks and SCSI transport code compiling all exported prototypes. Runtime signals include link login/logout, name-server and FDMI registration, discovery completion, remote-port READY/DELETE transitions, SCSI I/O completion and error handling, exchange timeout/retry behavior, FC-4 provider registration, and host statistics updates.
