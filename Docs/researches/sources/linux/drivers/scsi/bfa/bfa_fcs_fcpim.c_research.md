# Research: sources/linux/drivers/scsi/bfa/bfa_fcs_fcpim.c

## Purpose
Implements the FCS-layer FCP initiator nexus state machine. It performs PRLI negotiation with remote ports, determines target versus initiator role, creates and online/offlines the low-level BFA ITN object, posts driver notifications and AENs, exposes ITN attributes/statistics, and handles PRLO unsolicited frames.

## Important APIs/Data Structures
Public APIs include `bfa_fcs_itnim_create`, `bfa_fcs_itnim_delete`, `bfa_fcs_itnim_brp_online`, `bfa_fcs_itnim_rport_offline`, `bfa_fcs_itnim_is_initiator`, `bfa_fcs_itnim_get_online_state`, `bfa_fcs_itnim_lookup`, `bfa_fcs_itnim_attr_get`, `bfa_fcs_itnim_stats_get`, `bfa_fcs_itnim_stats_clear`, and `bfa_fcs_fcpim_uf_recv`. It centers on `struct bfa_fcs_itnim_s`, the `itnim_sm_table` state mapping, FCXP exchanges for PRLI, and low-level `struct bfa_itnim_s` handles from `bfa_fcpim.h`.

## Control Flow
Creation asks the bfad layer to allocate FCS and driver ITN objects, initializes PRLI capability flags, and starts offline. On FCS online, the state machine allocates or waits for an FCXP, builds and sends PRLI, then parses ACC/RJT response payloads. Successful PRLI for a target records sequence recovery, REC, confirmed-completion, and task-retry support before notifying the rport that FC-4 is online. Remote initiator responses move to a no-op initiator state.

After rport/HAL online notification, the code creates the low-level `bfa_itnim_s` if needed and calls `bfa_itnim_online`. BFA callbacks then move FCS ITN to online and notify bfad. Offline paths notify bfad, call `bfa_itnim_offline`, wait for BFA offline callback, and notify the rport that FC-4 is offline. PRLI failures retry on a timer up to `BFA_FCS_RPORT_MAX_RETRIES`, then trigger implicit LOGO. Delete frees the low-level ITN and returns the bfad allocation.

## Dependencies
Depends on `bfad_drv.h`, `bfa_fcs.h`, `bfa_fcbuild.h`, `bfad_im.h`, and `bfa_fcpim.h`. Runtime dependencies include FCXP allocation/send/discard/wait APIs, FC PRLI builders and parsers, BFA timers and state-machine helpers, rport state-machine events, low-level BFA ITN APIs, bfad ITN allocation/free and online/offline callbacks, logging, WWN formatting, and AEN vendor event posting.

## Integration Points
Rport discovery and login code calls this module when a remote port becomes ready for FC-4 negotiation or goes offline. The low-level FCPIM layer calls back through `bfa_cb_itnim_online`, `bfa_cb_itnim_offline`, `bfa_cb_itnim_tov_begin`, `bfa_cb_itnim_tov`, and `bfa_cb_itnim_sler`. The bfad initiator layer receives online/offline and timeout state updates. PRLO frames are routed from rport/lport unsolicited-frame handling to `bfa_fcs_fcpim_uf_recv`, which delegates PRLO processing back to the rport.

## Risks
The file coordinates two state machines, FCS ITN and low-level BFA ITN, so callback ordering is critical. PRLI FCXP allocation waits must be canceled on offline/delete to avoid stale callbacks. PRLI parse failure has a special path for remote initiators, and capability flags must only be trusted after a valid accept. AEN posting skips well-known addresses and depends on bfad queue availability. `bfa_fcs_itnim_get_online_state` treats both online and initiator no-op states as success, which callers must interpret carefully.

## Test/Build Signals
Build coverage requires both FCS and FCPIM objects. Tests should cover PRLI send allocation failure and later wait callback, PRLI ACC target parsing, PRLI ACC remote-initiator handling, LS_RJT command-not-supported behavior, retry timer exhaustion to implicit LOGO, offline/delete while PRLI is pending, BFA ITN online/offline callback sequencing, SLER callback to rport implicit LOGO, PRLO unsolicited frame routing, and attr/stat get/clear behavior for missing and present ITNs.
