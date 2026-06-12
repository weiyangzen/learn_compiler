# Research: sources/linux/drivers/scsi/bfa/bfa_fcs_rport.c

## Purpose
`bfa_fcs_rport.c` implements Fibre Channel Services remote-port management for the BFA SCSI driver. It creates and deletes FCS rport objects, drives PLOGI/ADISC/LOGO/name-server discovery, bridges FCS state to lower BFA rport hardware objects and initiator-target nexus objects, handles unsolicited ELS frames from remote ports, posts rport AENs, and runs the remote-port feature submodule used to learn remote port speed through RPSC2.

## Important APIs/data structures
- Creation and discovery APIs include `bfa_fcs_rport_create()`, `bfa_fcs_rport_create_by_wwn()`, `bfa_fcs_rport_plogi_create()`, `bfa_fcs_rport_plogi()`, `bfa_fcs_rport_scn()`, and `bfa_fcs_rport_lookup()`.
- Driver and lower-layer callbacks include `bfa_cb_rport_online()`, `bfa_cb_rport_offline()`, `bfa_cb_rport_scn_online()`, `bfa_cb_rport_scn_no_dev()`, `bfa_cb_rport_scn_offline()`, `bfa_cb_rport_qos_scn_flowid()`, and `bfa_cb_rport_qos_scn_prio()`.
- Query/configuration APIs include `bfa_fcs_rport_get_state()`, `bfa_fcs_rport_get_attr()`, `bfa_fcs_rport_set_del_timeout()`, `bfa_fcs_rport_set_max_logins()`, and `bfa_fcs_rport_prlo()`.
- The primary FSM maps `bfa_fcs_rport_sm_*` functions to `enum bfa_rport_state` through `rport_sm_table`.
- Important per-rport fields are `pid`, `old_pid`, `pwwn`, `nwwn`, `fc_cos`, `cisc`, `maxfrsize`, `scsi_function`, `itnim`, `bfa_rport`, `timer`, `fcxp`, retry counters, stats, and embedded `struct bfa_fcs_rpf_s rpf`.
- RPF uses `bfa_fcs_rpf_sm_*`, `BFA_FCS_RPF_RETRIES`, `rpsc_speed`, `assigned_speed`, `fcxp_wqe`, and `timer`.

## Control flow
Allocation is centralized in `bfa_fcs_rport_alloc()`. It enforces `bfa_fcs_rport_max_logins`, allocates driver-facing rport storage through `bfa_fcb_rport_alloc()`, creates an initiator nexus with `bfa_fcs_itnim_create()` when the lport is an initiator, links the rport into the lport queue, increments `fcs->num_rport_logins`, initializes the rport FSM to `uninit`, and initializes RPF for non-WKA ports. Freeing reverses those relationships, sends BFA rport delete if needed, offlines RPF/itnim state, unlinks from the lport, decrements the login count, and frees driver storage.

Active discovery starts either from a known FCID (`bfa_fcs_rport_create()` sends PLOGI) or a known WWN (`bfa_fcs_rport_create_by_wwn()` starts name-server address discovery). Received PLOGI paths update `pwwn`, `nwwn`, class-of-service, CISC, max frame size, and direct-attach BB credit, then enter the PLOGI-accept path. PLOGI response handling accepts successful logins, handles LS_RJT and retry paths, and moves to FC-4 online processing. Name-server responses (`GID_PN`/`GPN_ID`) update PID/PWWN or drive retry/offline behavior. ADISC paths validate whether a known remote port still matches the expected identity before returning online or forcing rediscovery/offline handling.

Once PLOGI is complete, the rport FSM first brings FC-4 logic online through `bfa_fcs_itnim` events. For target rports it creates or uses a lower `bfa_rport` and calls `bfa_rport_online()`. Online/offline callbacks from the lower BFA rport produce `RPSM_EVENT_HCB_ONLINE` and `RPSM_EVENT_HCB_OFFLINE`, which finalize FCS online/offline actions, log status, and post AENs. Deletion, LOGO receive/send, PRLO, fabric SCN, address change, and implicit LOGO all transition through dedicated offline, logo, delete-pending, or rediscovery states so that FCXP exchanges, timers, FC-4 state, and BFA rport state are unwound in order.

Unsolicited frame handling is limited to ELS frames. `bfa_fcs_rport_uf_recv()` dispatches LOGO, ADISC, PRLO, PRLI, and RPSC; unknown ELS commands get LS_RJT. PRLI is accepted for target roles and forwarded to `bfa_fcs_itnim` where appropriate. ADISC is accepted only when the initiator nexus is online. RPSC replies with local physical port speed information.

The RPF submodule starts when a non-WKA rport becomes online on a switched Brocade fabric. It sends RPSC2 with `bfa_fcs_rpf_send_rpsc2()`, waits for completion, retries transient errors up to `BFA_FCS_RPF_RETRIES`, updates firmware rport speed through `bfa_rport_speed()`, and moves to online/offline states as the parent rport changes.

## Dependencies
The file includes `bfad_drv.h`, `bfad_im.h`, `bfa_fcs.h`, and `bfa_fcbuild.h`. It depends on FCS lport/fabric helpers, FCXP allocation and send APIs, FC ELS frame builders/parsers, BFA lower rport APIs, initiator nexus APIs, physical port attributes, timers, list management, endian helpers, BFA logging/AEN support, and Fibre Channel constants for PLOGI, ADISC, LOGO, PRLI, PRLO, RPSC, LS_ACC, and LS_RJT.

## Integration points
The file sits between fabric discovery and SCSI transport setup. Lport and fabric code call into it when remote devices are discovered, when SCNs arrive, and when unsolicited frames are received. It calls `bfa_fcs_itnim_*` to bring SCSI initiator-target nexus state online/offline, `bfa_rport_create()/bfa_rport_online()/bfa_rport_speed()` to program lower hardware/firmware rport state, and `bfa_fcxp_*` to send ELS/name-server exchanges. BFAD-facing allocation and AEN hooks integrate with the Linux driver shell and vendor event reporting.

## Risks
The rport FSM has many asynchronous inputs: FCXP completions, timers, fabric SCNs, lower BFA callbacks, deletion, and unsolicited ELS frames. Missing a cancel/discard path can leave a stale FCXP callback or timer targeting freed rport memory. Login limits protect firmware resources, but allocation failure after partial setup must unwind `itnim` and driver storage correctly. Identity-sensitive paths depend on PWWN/PID consistency during address changes and ADISC; stale name-server data can force unnecessary offline/delete cycles. RPF speed discovery is Brocade-fabric specific and must tolerate unsupported RPSC2 responses without blocking rport online state. `bfa_sm_fault()` is used for unexpected events, so event ordering regressions are likely to be loud.

## Test/build signals
Build signals include successful compilation with FCS, FCXP, FC frame-builder, BFA rport, and BFAD interfaces. Runtime signals include successful PLOGI send/accept, PLOGI retry and timeout behavior, name-server rediscovery on fabric SCN, ADISC validation, lower `bfa_rport_online()`/offline callbacks, correct `bfa_fcs_rport_get_attr()` contents, LOGO/PRLO handling, rport deletion after ageout, login-limit enforcement, QoS AEN posting, RPSC/RPSC2 speed update behavior, and clean behavior when FCXP allocation is delayed and later cancelled.
