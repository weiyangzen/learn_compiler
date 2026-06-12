# Research: sources/linux/drivers/scsi/bfa/bfa_fcs_lport.c

## Purpose

`bfa_fcs_lport.c` implements the Fibre Channel Services logical-port layer for the QLogic/Brocade BR-series SCSI driver. It owns logical port lifecycle, unsolicited frame dispatch, local remote-port bookkeeping, topology-specific online/offline actions, fabric service registration, RSCN processing, and NPIV virtual-port control.

The file is not a narrow lport-only module. It also contains the sub-state machines used by a switched-fabric lport: Name Server (NS), Management Server (MS), Fabric Device Management Interface (FDMI), State Change Notification (SCN), plus the virtual-port (vport) state machine and callbacks from the lower-level login-services path.

## Important APIs and Data Structures

- `struct bfa_fcs_lport_s`: central logical-port object. This file reads and mutates its `fcs`, `fabric`, `vport`, `lp_tag`, `port_cfg`, `pid`, `rport_q`, `num_rports`, `port_topo`, `stats`, and `bfad_port` fields.
- `struct bfa_fcs_rport_s`: remote ports linked on `lport->rport_q`; lookup helpers match by current PID, old PID, PWWN, or `(PWWN, PID)`.
- `struct bfa_fcs_lport_ns_s`, `struct bfa_fcs_lport_ms_s`, `struct bfa_fcs_lport_fdmi_s`, and `struct bfa_fcs_lport_scn_s`: embedded service state-machine contexts obtained through `BFA_FCS_GET_*_FROM_PORT()` macros.
- `struct bfa_fcs_vport_s`: NPIV virtual-port object. Its state is separate from the embedded lport state and is mapped to public `enum bfa_vport_state` values through `vport_sm_table`.
- `__port_action[]`: topology dispatch table keyed by `port->fabric->fab_type`; it selects switched-fabric, direct N2N, loop, or unknown `init/online/offline` handlers.
- `loop_alpa_map[]`: static 128-entry ALPA-to-LIXA map used to translate loop ALPA bitmap positions into loop remote-port IDs.
- Public lport APIs include `bfa_fcs_lport_attach()`, `bfa_fcs_lport_init()`, `bfa_fcs_lport_online()`, `bfa_fcs_lport_offline()`, `bfa_fcs_lport_stop()`, `bfa_fcs_lport_delete()`, `bfa_fcs_lport_is_online()`, `bfa_fcs_lport_get_attr()`, `bfa_fcs_lport_get_stats()`, and `bfa_fcs_lport_clear_stats()`.
- Public vport APIs include `bfa_fcs_vport_create()`, `bfa_fcs_pbc_vport_create()`, `bfa_fcs_vport_start()`, `bfa_fcs_vport_stop()`, `bfa_fcs_vport_delete()`, `bfa_fcs_vport_get_attr()`, and `bfa_fcs_vport_lookup()`.
- External callback entry points in this file are `bfa_fcs_lport_uf_recv()`, `bfa_cb_lps_fdisc_comp()`, `bfa_cb_lps_fdisclogo_comp()`, and `bfa_cb_lps_cvl_event()`.

## Control Flow

The lport lifecycle state machine starts in `bfa_fcs_lport_sm_uninit`. `bfa_fcs_lport_init()` sets that state, posts a `BFA_FCS_PORT_SM_CREATE` event, and transitions to `init`. Fabric/vport completion calls `bfa_fcs_lport_online()`, which transitions to `online` and runs `bfa_fcs_lport_online_actions()`. Going offline runs `bfa_fcs_lport_offline_actions()`, which invokes topology-specific offline handlers and sends implicit LOGO events to every known rport. Stop/delete either complete immediately when there are no rports or move into `stopping`/`deleting` until `BFA_FCS_PORT_SM_DELRPORT` drains `num_rports`.

Unsolicited frame dispatch is centralized in `bfa_fcs_lport_uf_recv()`. If the lport is offline, only direct-attach early PLOGI gets an LS_RJT; other frames are dropped and counted. When online, PLOGI, ECHO, RNID, BLS ABTS, and FC-GS frames are handled before rport lookup. Known rport traffic is delegated to `bfa_fcs_rport_uf_recv()`. Unknown ELS RSCN is handled locally by `bfa_fcs_lport_scn_process_rscn()`, while LOGO and PRLI have TODO stubs, and unsupported ELS commands receive LS_RJT.

PLOGI handling first rejects minimum-configuration mode or invalid login parameters. Direct attach may adopt a remote-assigned local PID, provided it is not a well-known address. Existing rports are found first by PWWN, then PID. Same-PID different-PWWN conflicts trigger implicit LOGO for the old rport and create a new rport from the incoming PLOGI; crossing PLOGIs are passed to the existing rport.

Topology handlers branch at lport online/offline. Switched fabric initializes NS, SCN, and MS; online starts NS and SCR registration; offline shuts NS, SCN, and MS down. N2N compares local and remote PWWNs: the higher PWWN side assigns `N2N_LOCAL_PID`, sets the LPS N2N PID, and creates or reuses the single remote rport at `N2N_REMOTE_PID`. Loop online reads ALPA bitmap data from the physical fcport and creates missing rports for every discovered ALPA except the local ALPA.

The NS state machine logs into the name server, registers node and symbolic names, registers FC4 types and features, and optionally performs `GID_FT` discovery. `GID_FT` responses are filtered to avoid discovering the same base port or sibling vports, then create or notify rports. Minimum-configuration mode skips fabric discovery and creates boot-target rports from firmware boot WWNs.

The MS state machine logs into the management server after NS registration, starts FDMI registration, then for the base port queries GMAL for switch management address and GFN for fabric name. Fabric-name RSCN events cause a GFN refresh when MS is online.

The FDMI state machine registers HBA attributes (`RHBA`) for base ports, registers virtual ports with `RPRT`, and registers port attributes with `RPA`. It uses a short retry path and intentionally sends extended attributes only on the first attempt, falling back to a smaller payload on retry.

The SCN state machine sends SCR, retries on error, and processes received RSCNs. Port-ID RSCNs notify or create the affected rport; area/domain/fabric RSCNs notify matching rports and trigger a fresh NS query. Fabric-name RSCNs are routed to MS instead.

The vport state machine manages NPIV creation, FDISC retries, FDISC response classification, online/offline notification to the embedded lport, and LOGO during stop/delete. Creation validates WWNs, duplicate vports, max-vport limits, and LPS allocation before attaching and initializing the embedded lport. LPS callbacks translate hardware/login status into vport state-machine events.

## Dependencies

This source includes `bfad_drv.h`, `bfad_im.h`, `bfa_fcs.h`, `bfa_fcbuild.h`, and `bfa_fc.h`. It depends heavily on driver framework primitives: `bfa_sm_*` state-machine helpers, `bfa_timer_start/stop`, Linux list operations, `WARN_ON`, byte-order helpers, and kernel logging.

Protocol construction and parsing come from FC helpers such as `fc_plogi_build()`, `fc_plogi_parse()`, `fc_ls_rjt_build()`, `fc_ls_acc_build()`, `fc_gs_rjt_build()`, `fc_fdmi_reqhdr_build()`, `fc_rspnid_build()`, `fc_gid_ft_build()`, `fc_scr_build()`, `fc_rnid_acc_build()`, and related FC-GS/ELS builders. Asynchronous transport goes through `bfa_fcs_fcxp_alloc()`, `bfa_fcs_fcxp_alloc_wait()`, `bfa_fcxp_send()`, `bfa_fcxp_discard()`, and `bfa_fcxp_walloc_cancel()`.

The file integrates with fabric, rport, LPS, IOC, physical fcport, and bfad layers through functions including `bfa_fcs_vf_lookup()`, `bfa_fcs_fabric_addvport()`, `bfa_fcs_fabric_delvport()`, `bfa_fcs_fabric_npiv_capable()`, `bfa_fcs_rport_create()`, `bfa_fcs_rport_plogi_create()`, `bfa_fcs_rport_scn()`, `bfa_lps_fdisc()`, `bfa_lps_fdisclogo()`, `bfa_lps_alloc()`, `bfa_lps_delete()`, `bfa_ioc_get_*()`, `bfa_fcport_get_attr()`, and `bfad_im_post_vendor_event()`.

## Integration Points

- Fabric code calls lport online/offline/stop/delete APIs and receives base-port wait-count completion through `fabric->wc` and `fabric->stop_wc`.
- Rport code calls `bfa_fcs_lport_add_rport()` and `bfa_fcs_lport_del_rport()`; lport state depends on `num_rports` reaching zero for stop/delete completion.
- The unsolicited frame receive path is the integration point from lower-level FC receive into lport/rport/fabric service protocol handling.
- NS discovery is the integration point that turns fabric directory responses into rport creation and rport SCN notifications.
- SCN RSCN processing links fabric change notifications to rport refresh and NS rediscovery.
- MS/FDMI registration publishes host, HBA, port, fabric, and driver metadata to fabric management services.
- Vport APIs are called by OS/driver vport management and coordinate with LPS callbacks for FDISC and FDISC LOGO completion.
- AEN posting and `BFA_LOG` calls report lport/vport lifecycle and NPIV failures to the bfad upper layer.

## Risks

- The file contains many asynchronous state machines that share `port`, `fcxp`, timer, and wait-queue state. Incorrect event ordering can leak waits, discard an active exchange, or fault the state machine.
- Lport stop/delete completion depends on accurate rport queue accounting. Missing `bfa_fcs_lport_del_rport()` or incorrect `num_rports` updates can leave the port stuck in `stopping` or `deleting`.
- `bfa_fcs_lport_set_symname()` uses `strcpy()` into `port_cfg.sym_name.symname`; callers must provide a bounded string matching the destination capacity.
- Several FDMI and symbolic-name builders assemble variable-length payloads into fixed FCXP request buffers. Length accounting, alignment with `fc_roundup()`, and first-attempt extended attributes are important overflow and interoperability points.
- `bfa_fcs_lport_ns_gid_ft_response()` returns without sending a state-machine event when `resid_len != 0`, which can leave the NS state in `gid_ft` waiting unless another event arrives.
- Direct-attach and loop topology code relies on byte-order conversions around three-byte PIDs and ALPAs; mistakes here would create unmatchable rports or skip local-port filtering.
- Some protocol handling is intentionally incomplete: received LOGO and PRLI for unknown rports are TODO stubs, and unsupported ELS/FC-GS commands are rejected.
- `bfa_fcs_lport_ns_util_send_rspn_id()` builds a zeroed symbolic-name buffer for non-vports instead of pointing at the current port symbolic name, unlike the main `bfa_fcs_lport_ns_send_rspn_id()` path; this is a behavior worth preserving or auditing carefully before changing.

## Test and Build Signals

- This is kernel driver C code; compile coverage should come from building the `drivers/scsi/bfa` driver with the surrounding kernel configuration that enables the BFA SCSI driver.
- Useful static checks include compiler warnings for this file, sparse/endian checks around three-byte FC IDs and `cpu_to_be*`/`be*_to_cpu` usage, and smatch/coccinelle checks for state-machine/event misuse, allocation-wait cancellation, and string bounds.
- Runtime validation should exercise switched-fabric login through NS, SCR, MS, and FDMI; N2N PLOGI crossing; loop ALPA discovery; RSCN formats; lport stop/delete while rports exist; vport FDISC success, retry, duplicate-WWN rejection, fabric-max rejection, stop, delete, and CVL recovery.
- Counters in `struct bfa_lport_stats_s` and `vport->vport_stats` provide observable signals for PLOGI sends/accepts/rejects, FCXP allocation waits, retries, timeouts, RSCN counts, and FDISC/LOGO behavior.
- No standalone unit tests or build scripts are present in this source file. Verification depends on the larger kernel driver build plus FC fabric or simulated FC service behavior.
