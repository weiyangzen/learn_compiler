# Research: sources/linux/drivers/scsi/libfc/fc_lport.c

## Purpose

`fc_lport.c` implements libfc local-port lifecycle, login/logoff state machines, FC transport attributes/statistics, ELS receive dispatch for local-port-level requests, name-server and FDMI registration, link-up/link-down handling, and BSG passthrough for ELS/CT commands.

## Important APIs/data structures

- The local-port state machine uses `enum fc_lport_state` values such as disabled, reset, FLOGI, DNS, name-server registration states, FDMI states, SCR, ready, and LOGO; `fc_lport_state_names[]` maps them for logging.
- `struct fc_bsg_info` tracks an outstanding BSG passthrough job, response code, reply scatterlist, entry count, and offset.
- Exported lifecycle/transport APIs include `fc_fabric_login()`, `fc_fabric_logoff()`, `fc_linkup()`, `fc_linkdown()`, `fc_lport_reset()`, `fc_lport_destroy()`, `fc_lport_config()`, `fc_lport_init()`, `fc_lport_recv()`, `fc_lport_bsg_request()`, and host attribute/stat helpers.
- `fc_lport_els_prov` is the passive ELS FC-4 provider that routes incoming ELS frames to lport/rport/discovery handlers.
- The lport uses `lp_mutex`, delayed `retry_work`, discovery callbacks, rport callbacks, and low-level transport-template hooks in `lport->tt`.

## Control flow

Login starts with `fc_fabric_login()`, which transitions disabled/logged-out ports through reset. `__fc_linkup()` moves a reset port into FLOGI. `fc_lport_enter_flogi()` sends FLOGI or FDISC, and `fc_lport_flogi_resp()` validates LS_ACC, negotiates MFS and timeout values, records fabric/port IDs, detects point-to-point mode, and either creates a PTP rport or enters DNS. DNS creates a directory-server rport; when that rport reports ready, the lport registers RNN_ID, optional symbolic names, RFT_ID, and RFF_ID through CT requests. If FDMI is enabled, the lport registers/de-registers HBA and port attributes with the management server, falling back from FDMI v2 to v1 on specific failures. SCR registration then leads to `fc_lport_enter_ready()`, which marks the port ready, updates vports, and starts discovery unless in point-to-point mode.

Receive dispatch enters through `fc_lport_recv()`, which uses RCU to find a passive FC-4 provider by frame type. ELS frames go to `fc_lport_recv_els_req()`, where FLOGI/LOGO/RSCN/ECHO/RLIR/RNID are handled locally or delegated to discovery/rport logic. Linkdown enters reset and invokes FCP cleanup. Fabric logoff stops discovery, logs off DNS, flushes rport events, sends LOGO, and cancels retries.

BSG requests lock the lport, identify host/rport ELS or CT message type, allocate a frame, copy request scatterlist data into the payload, send an exchange, and accumulate response frames back into the reply scatterlist until final EOF/sequence flags arrive.

## Dependencies

This file depends on SCSI FC transport attributes and BSG, libfc public types, FC ELS/CT/GS/FDMI protocol structs, frame allocation/header helpers, the discovery and rport modules, exchange send/reset hooks, and FCP cleanup hooks. It also uses kernel delayed work, mutexes, scatterlists, unaligned accessors, and per-CPU statistics.

## Integration points

Low-level drivers call `fc_lport_config()`, `fc_lport_init()`, `fc_fabric_login()`, `fc_linkup()`, `fc_linkdown()`, and may provide transport-template callbacks such as `frame_send`, `elsct_send`, `exch_mgr_reset`, `disc_start`, `disc_stop`, `lport_set_port_id`, and `get_lesb`. Rport callbacks notify DNS/FDMI readiness. Discovery callbacks reset on failure. NPIV helpers are called through `fc_vports_linkchange()`. The FC transport class queries port state, speed, stats, and BSG handling through exported functions.

## Risks

The file uses broad `lp_mutex` locking and documented lock ordering with discovery and rport mutexes; violations can deadlock callbacks. Login state transitions are retry-driven and asynchronous, so stale responses must be ignored based on current state. Point-to-point and point-to-multipoint paths diverge around FLOGI and local IDs. FDMI payload sizing is manual and version-dependent. BSG response aggregation must correctly detect final frames and avoid over-reporting reply length.

## Test/build signals

Build signals include resolution of FC transport, BSG, ELS/CT/FDMI, discovery, rport, and exchange symbols. Runtime signals include successful FLOGI/FDISC to DNS/name-server/SCR progression, correct transition to `LPORT_ST_READY`, discovery start, valid host port attributes/statistics, linkdown cleanup of FCP exchanges, successful fabric LOGO, correct responses to ECHO/RNID/RLIR, and BSG ELS/CT passthrough completing with expected `FC_CTELS_STATUS_*`.
