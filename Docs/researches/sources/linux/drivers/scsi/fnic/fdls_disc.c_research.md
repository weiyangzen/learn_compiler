# Research: sources/linux/drivers/scsi/fnic/fdls_disc.c

## Purpose

`fdls_disc.c` implements fnic Fibre Channel discovery above FCoE/FIP. It manages fabric login and service registration, FDMI registration, target discovery and login, RSCN processing, FC frame validation/demultiplexing, ABTS/retry recovery, OXID allocation/reclamation, and link-down cleanup.

## Important APIs/Data Structures

- Frame/OXID helpers include `fdls_alloc_frame()`, `fdls_alloc_oxid()`, `fdls_free_oxid()`, `fdls_schedule_oxid_free()`, `fdls_reclaim_oxid_handler()`, and `fdls_reset_oxid_pool()`.
- Timer helpers include `fnic_del_fabric_timer_sync()`, `fnic_del_tport_timer_sync()`, `fdls_fabric_timer_callback()`, `fdls_fdmi_timer_callback()`, and `fdls_tport_timer_callback()`.
- Frame initialization helpers create PLOGI, LS_ACC, LS_RJT, LOGO, and ABTS frames.
- Fabric send paths include FLOGI, fabric PLOGI, RPN_ID, SCR, GPN_FT, RFT_ID, RFF_ID, fabric LOGO, and fabric ABTS.
- FDMI send and response paths include FDMI PLOGI, RHBA, RPA, FDMI ABTS, registration ACK handling, and retry.
- Target paths include tport creation/search/delete, target PLOGI/PRLI/ADISC/LOGO/ABTS send and response handlers, nexus restart, and SCSI rport event queueing.
- Receive path entry points are `fnic_fdls_validate_and_get_frame_type()` and `fnic_fdls_recv_frame()`.
- Public lifecycle functions include `fnic_fdls_disc_start()`, `fnic_fdls_disc_init()`, and `fnic_fdls_link_down()`.

## Control Flow

Discovery starts with `fnic_fdls_disc_start()`. In non-FIP mode it may reset firmware on first link-up, sends fabric FLOGI, and enters `FDLS_STATE_FABRIC_FLOGI`. In FIP mode, FIP already completed FLOGI, so it starts at fabric PLOGI. Fabric discovery then proceeds through fabric PLOGI, RPN_ID, RFT_ID, RFF_ID, SCR, and GPN_FT. Each outbound request allocates an OXID, sends an FC/FCoE frame, and arms a fabric timer.

Receive processing enters `fnic_fdls_recv_frame()`, which computes the FC header offset, dumps debug metadata, calls `fnic_fdls_validate_and_get_frame_type()`, and dispatches to specific handlers. The validator checks common destination/CS_CTL rules, BLS ABTS requests and responses, unsolicited ELS requests, and solicited responses by decoding the OXID frame type.

Target discovery is driven by GPN_FT responses. `fdls_process_gpn_ft_tgt_list()` creates or marks tports from name-server results, removes stale ports during RSCN-driven discovery, and then `fdls_tgt_discovery_start()` sends ADISC for changed ready ports or PLOGI for new ports. Target login advances PLOGI to PRLI to READY; PRLI success queues a `TGT_EV_RPORT_ADD` event for the SCSI transport path.

Retries and aborts are timer-driven. If a fabric or target request times out, the first timeout generally sends ABTS. If ABTS times out, the OXID is scheduled for delayed reclaim and the request is retried or the tport/fabric discovery step is restarted. LS_RJT BUSY/UNABLE responses mark `FNIC_FDLS_RETRY_FRAME` so the timer path retries. FDMI has a parallel pending-bit and timer model.

RSCN handling validates payload length, marks existing tports for ADISC, detects new ports, optionally queues PC-RSCN host reset work, sends GPN_FT, and replies with LS_ACC. LOGO, ADISC, RLS, ECHO, RRQ, unsupported ELS, and ABTS requests receive appropriate accept/reject/cleanup behavior. Link down sets fabric state to linkdown, resets firmware, deletes tports, stops FDMI, and clears FDMI active state.

## Dependencies

- Includes `fnic.h`, `fdls_fc.h`, `fnic_fdls.h`, FC FCP headers, SCSI transport FC, workqueue support, and utsname support.
- Uses frame structures and macros from `fdls_fc.h`.
- Uses central fnic fields from `fnic.h`: `fnic_lock`, `lock_flags`, frame pools, tport event list/work, reset state, link counters, vNIC device, host, logging, and iport state.
- Integrates with FIP through `fnic_fdls_disc_start()` when FIP FLOGI completes and through FIP cleanup/link-down paths.
- Calls external helpers visible through headers or prototypes, including `fnic_send_fcoe_frame()`, `fnic_fdls_register_portid()`, `fnic_fdls_learn_fcoe_macs()`, `fnic_fcpio_reset()`, `fnic_rport_exch_reset()`, `vnic_dev_add_addr()`, `vnic_dev_fw_info()`, and SCSI FC host APIs.

## Integration Points

This file is the bridge between raw FC/FCoE frames and the SCSI transport-facing target model. Fabric success updates `fc_host_fabric_name()` and `fc_host_port_id()`. Target success queues rport add events; target deletion queues rport delete or local tport delete events. Firmware and vNIC integration happen through FLOGI registration, firmware reset, MAC address programming, and exchange reset calls. FDMI reports adapter and port identity using vNIC firmware info, driver version, host number, and hostname.

## Risks

- The file is highly stateful; valid behavior depends on matching iport fabric state, tport state, OXID, retry flags, and timer pending flags.
- Several paths drop and reacquire `fnic_lock` around reset or SCSI transport work; callers must preserve assumptions about object lifetime and state.
- Delayed OXID reclamation avoids premature reuse, but leaks or duplicate frees are possible if active OXID pointers and reclaim list state diverge.
- Receive validation is complex and security-sensitive because it parses remote FC frames and uses variable-length RSCN/GPN_FT payloads.
- FDMI frame sizing is manually computed from variable attribute offsets; structure and attribute-length changes require careful size review.
- Tport deletion can either queue SCSI transport work or free locally, so users must not reference a tport after delete paths unless ownership is clear.

## Test/Build Signals

- Build signals include successful compilation with FC, SCSI transport, timer, workqueue, and vNIC dependencies.
- Discovery tests should cover FLOGI/PLOGI/RPN_ID/RFT_ID/RFF_ID/SCR/GPN_FT success and reject cases, FIP and non-FIP starts, and FDMI enabled/disabled behavior.
- Target tests should cover new target PLOGI/PRLI, ADISC after RSCN, LOGO cleanup, GPN_FT stale target removal, PRLI non-target rejection, and nexus restart on out-of-state responses.
- Recovery tests should cover request timeout, ABTS response, ABTS timeout, OXID delayed reclaim, link down, CVL-triggered link down through FIP, and PC-RSCN reset queuing.
- Runtime signals include `FNIC_FCS_DBG` logs, iport/tport state transitions, SCSI rport add/delete events, FC host port ID/fabric name updates, and atomic iport statistics.
