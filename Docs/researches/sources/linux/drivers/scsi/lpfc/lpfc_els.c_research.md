# Research: sources/linux/drivers/scsi/lpfc/lpfc_els.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2edf671a56da_0001: lines 1-8377
- chunk_516c53e37330_0002: lines 8378-12579

## Synthesized Findings

### chunk_2edf671a56da_0001 lines 1-8377

# Chunk Research: chunk_2edf671a56da_0001

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_els.c`
Line range: 1-8377

## Scope and Role

This chunk covers the first major portion of the LPFC Extended Link Service implementation. It starts with includes, forward declarations, and generic ELS IOCB allocation helpers, then implements fabric login/discovery issuance and completion paths, ELS retry and delayed-retry policy, ELS response builders, diagnostic ELS support, RDP/LCB handling, and the beginning of RSCN processing. The chunk ends inside `lpfc_els_handle_rscn()`, so the complete RSCN name-server query path continues outside this report.

The file is kernel driver code for Broadcom/Emulex Fibre Channel HBAs. It depends on LPFC core structures (`struct lpfc_hba`, `struct lpfc_vport`, `struct lpfc_nodelist`, `struct lpfc_iocbq`), SLI3/SLI4 transport helpers, mailbox helpers, FC-LS payload definitions, SCSI transport event reporting, and several discovery state-machine routines defined elsewhere.

## APIs and Entry Points in This Chunk

- `lpfc_els_chk_latt()` detects pending link attention during discovery on pre-SLI4 adapters, marks `FC_ABORT_DISCOVERY`, and may issue `CLEAR_LA`.
- `lpfc_prep_els_iocb()` allocates and initializes a generic ELS IOCB/WQE, DMA command buffer, optional response buffer, and BPL entries for later command-specific filling.
- Fabric/VFI setup APIs include `lpfc_issue_fabric_reglogin()`, `lpfc_issue_reg_vfi()`, and `lpfc_issue_unreg_vfi()`.
- FLOGI issuance and completion are handled by `lpfc_issue_els_flogi()`, `lpfc_cmpl_els_flogi()`, `lpfc_cmpl_els_flogi_fabric()`, `lpfc_cmpl_els_flogi_nport()`, `lpfc_initial_flogi()`, and `lpfc_els_abort_flogi()`.
- FDISC appears as a forward-referenced command here through `lpfc_initial_fdisc()`, retry logic, and declarations; its implementation is outside this chunk.
- PLOGI/PRLI/ADISC/LOGO flows are implemented through `lpfc_issue_els_plogi()`, `lpfc_cmpl_els_plogi()`, `lpfc_issue_els_prli()`, `lpfc_cmpl_els_prli()`, `lpfc_issue_els_adisc()`, `lpfc_cmpl_els_adisc()`, `lpfc_issue_els_logo()`, and `lpfc_cmpl_els_logo()`.
- Discovery fan-out helpers `lpfc_more_plogi()`, `lpfc_more_adisc()`, `lpfc_els_disc_plogi()`, `lpfc_els_disc_adisc()`, `lpfc_adisc_done()`, and `lpfc_rscn_disc()` control bounded discovery concurrency.
- `lpfc_els_retry()`, `lpfc_els_retry_delay()`, `lpfc_els_retry_delay_handler()`, and `lpfc_cancel_retry_delay_tmo()` implement command retry policy, delayed timers, and worker event handoff.
- Memory/resource cleanup is centralized in `lpfc_els_free_data()`, `lpfc_els_free_bpl()`, and `lpfc_els_free_iocb()`.
- Response helpers include `lpfc_els_rsp_acc()`, `lpfc_els_rsp_reject()`, `lpfc_els_rsp_adisc_acc()`, `lpfc_els_rsp_prli_acc()`, `lpfc_els_rsp_rnid_acc()`, `lpfc_els_rsp_echo_acc()`, `lpfc_issue_els_edc_rsp()`, and completion callbacks `lpfc_cmpl_els_rsp()` and `lpfc_cmpl_els_logo_acc()`.
- Fabric diagnostic functions include `lpfc_issue_els_scr()`, `lpfc_issue_els_rscn()`, `lpfc_issue_els_farpr()`, `lpfc_issue_els_rdf()`, `lpfc_els_rcv_rdf()`, `lpfc_issue_els_edc()`, and `lpfc_cmpl_els_edc()`.
- RDP and LCB processing includes descriptor-format helpers, synchronous/asynchronous SFP/mailbox fetch helpers, `lpfc_els_rcv_rdp()`, `lpfc_els_rdp_cmpl()`, `lpfc_els_rcv_lcb()`, `lpfc_sli4_set_beacon()`, and `lpfc_els_lcb_rsp()`.
- RSCN processing begins with `lpfc_els_flush_rscn()`, `lpfc_rscn_payload_check()`, `lpfc_rscn_recovery_check()`, `lpfc_send_rscn_event()`, `lpfc_els_rcv_rscn()`, and the beginning of `lpfc_els_handle_rscn()`.

## Control Flow

The common send path starts with `lpfc_prep_els_iocb()`. Callers fill the payload, assign a completion callback, take an `ndlp` reference with `lpfc_nlp_get()`, then submit through either `lpfc_sli_issue_iocb()` or the fabric-gated `lpfc_issue_fabric_iocb()`. Completion callbacks read transport status through `get_job_ulpstatus()` and `get_job_word4()`, optionally retry through `lpfc_els_retry()`, call the discovery state machine, release IOCB buffers, and drop the held node reference.

FLOGI is the initial topology discriminator. `lpfc_issue_els_flogi()` sends service parameters to the fabric DID and sets `HBA_FLOGI_ISSUED`/`HBA_FLOGI_OUTSTANDING`. `lpfc_cmpl_els_flogi()` handles FIP FCF failover on failure, retries when policy allows, and on success parses the LS_ACC service parameters. Fabric responses go through `lpfc_cmpl_els_flogi_fabric()`, which updates RATOV/EDTOV, fabric names, NPIV support, VFI/RPI registration requirements, and may start SCR/name-server discovery. Point-to-point responses go through `lpfc_cmpl_els_flogi_nport()`, which assigns local/remote NPort IDs based on WWPN ordering and starts PLOGI or waits for the peer.

PLOGI, PRLI, and ADISC are driven by node state. PLOGI completion confirms the remote WWPN with `lpfc_plogi_confirm_nport()`, which may swap or replace `ndlp` objects while preserving flags, states, NVMe rport pointers, FC4 type, and active RRQ bitmaps. PRLI supports both FCP and NVMe FC4 types; `lpfc_issue_els_prli()` can send two PRLIs from a single call and tracks outstanding PRLIs with `vport->fc_prli_sent` and `ndlp->fc4_prli_sent`. ADISC validates existing logins before PLOGI-based rediscovery.

Discovery fan-out uses `vport->num_disc_nodes` and `vport->cfg_discovery_threads`. `lpfc_els_disc_adisc()` and `lpfc_els_disc_plogi()` walk `vport->fc_nodes`, issue work for NPR nodes, and set `FC_NLP_MORE` when more work remains. Completion paths call `lpfc_more_adisc()` or `lpfc_more_plogi()` to continue issuing work until counters reach zero, at which point discovery timers are cancelled and RSCN processing may resume.

The retry path is status-specific. `lpfc_els_retry()` handles local rejects, remote/fabric busy/reject statuses, LS_RJT reason and explanation codes, FLOGI infinite retry outside loopback, FDISC retry up to devloss timeout, FDMI retry, special NVMe PRLI point-to-point rejection handling, and optional link reset after name-server PLOGI sequence timeout. Delayed retry stores `ndlp->nlp_last_elscmd`, `ndlp->nlp_retry`, sets `NLP_DELAY_TMO`, arms `nlp_delayfunc`, and later reissues from `lpfc_els_retry_delay_handler()`.

Response control flow mirrors unsolicited ELS handling. `lpfc_els_rsp_acc()` builds ACC payloads for generic ACC, FLOGI/PLOGI service parameters, PRLO, and RDF; `lpfc_els_rsp_reject()` builds LS_RJT. `lpfc_cmpl_els_rsp()` optionally issues a deferred mailbox register-login after an ACC, handles point-to-point registration shortcut behavior, clears response-related flags, and applies special NPIV/drop-node and deferred-FLOGI-ACC reference cleanup rules.

Diagnostic control flow negotiates fabric capabilities. SCR and RDF use `lpfc_cmpl_els_disc_cmd()` with one timeout retry. EDC uses the same completion wrapper but delegates to `lpfc_cmpl_els_edc()`, which parses TLV descriptors, chooses least-common congestion signal settings, logs link fault descriptors, and falls back to FPIN-only RDF behavior if no usable congestion descriptor is received. RDP collects SFP page A0/A2 and link statistics through mailbox operations and sends a multi-descriptor ACC or LS_RJT. LCB validates beacon requests, sends a SET_BEACON_CONFIG mailbox, then returns ACC or LS_RJT from the mailbox completion.

RSCN receive flow begins in `lpfc_els_rcv_rscn()`. It posts vendor and FC transport events, ignores point-to-point and early-discovery cases after ACC, filters NPIV self-vport-only RSCNs, serializes access to `fc_rscn_id_list` with `fc_rscn_flush`, merges or queues deferred payloads where possible, sets `FC_RSCN_MODE`/`FC_RSCN_DEFERRED`/`FC_RSCN_DISCOVERY`, sends ACC, triggers node recovery for affected nodes, and calls `lpfc_els_handle_rscn()`.

## State and Data Mutations

- `vport->fc_flag` is central: this chunk sets and clears `FC_ABORT_DISCOVERY`, `FC_FABRIC`, `FC_PUBLIC_LOOP`, `FC_PT2PT`, `FC_PT2PT_PLOGI`, `FC_PT2PT_NO_NVME`, `FC_DISC_DELAYED`, `FC_VPORT_NEEDS_REG_VPI`, `FC_VPORT_NEEDS_INIT_VPI`, `FC_VFI_REGISTERED`, `FC_NLP_MORE`, `FC_NDISC_ACTIVE`, `FC_RSCN_MODE`, `FC_RSCN_DISCOVERY`, `FC_RSCN_DEFERRED`, and timer-related flags.
- `vport` topology/service state is updated through `fc_myDID`, `fc_prevDID`, fabric names, `fc_sparam`, `fc_rscn_id_list`, `fc_rscn_id_cnt`, `fc_rscn_flush`, `fc_ns_retry`, `num_disc_nodes`, `fc_prli_sent`, VMID flags, and FDMI masks.
- `phba` state includes link timing (`fc_ratov`, `fc_edtov`), fabric parameters (`fc_fabparam`), FCF discovery flags, FIP CVL event tags, `hba_flag`, `link_flag`, congestion settings (`cgn_reg_signal`, `cgn_reg_fpin`, `cgn_sig_freq`), SFP alarm/warning state, and ELS statistics counters.
- `ndlp` state is heavily mutated: `nlp_state`, `nlp_prev_state`, `nlp_flag`, `nlp_type`, `nlp_fc4_type`, `nlp_fcp_info`, `fc4_xpt_flags`, `nlp_rpi`, `nlp_DID`, `nlp_retry`, `nlp_last_elscmd`, `nlp_defer_did`, `vmid_support`, NVMe first burst fields, active RRQ bitmaps, `rport`, and `nrport`.
- Reference lifetime is explicit. Most submitted IOCBs take an `ndlp` reference before issue and completions call `lpfc_els_free_iocb()` plus `lpfc_nlp_put()`. Some paths add extra references for deferred work, mailbox callbacks, RDP/LCB contexts, or point-to-point deferred FLOGI ACC; these have matching cleanup in timer, mailbox, or completion paths.
- DMA ownership is transferred in a few places. RSCN deferral stores `cmdiocb->cmd_dmabuf` in `vport->fc_rscn_id_list` and nulls `cmdiocb->cmd_dmabuf` so the generic unsolicited cleanup will not free it.

## Dependencies

This chunk depends on FC-LS and SCSI transport structures from Linux headers (`fc_els_*`, RDP/LCB/RDF/EDC descriptors, `fc_host_post_event()`, `fc_host_post_vendor_event()`) and LPFC-local hardware/state APIs from included headers. Important external helpers include `lpfc_sli_get_iocbq()`, `lpfc_sli_prep_els_req_rsp()`, `lpfc_sli_issue_iocb()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, mailbox builders such as `lpfc_reg_rpi()`, `lpfc_reg_vfi()`, `lpfc_config_link()`, `lpfc_unreg_vfi()`, and discovery helpers such as `lpfc_disc_state_machine()`, `lpfc_disc_start()`, `lpfc_do_scr_ns_plogi()`, `lpfc_start_fdiscs()`, `lpfc_issue_gidft()`, and `lpfc_issue_gidpt()`.

Concurrency and lifetime depend on kernel primitives and LPFC locks: `phba->hbalock`, `ndlp->lock`, `shost->host_lock`, timers, work events, mempools, krefs, DMA mailbox buffers, and list traversal macros. SLI4 paths rely on WQE bitfield helpers (`bf_get`/`bf_set`) while SLI3 paths manipulate IOCB fields directly.

## Risks and Edge Cases

- Node reference balancing is intricate. Many error and retry paths manually pair `lpfc_nlp_get()`, `lpfc_nlp_put()`, `NLP_DROPPED`, mailbox-held refs, and delayed retry refs; mistakes can leak nodes or free them while completions still refer to them.
- `lpfc_plogi_confirm_nport()` swaps `ndlp` identities and selected state between nodes while preserving transport and RRQ state. This is sensitive to locking, stale pointers, and assumptions about duplicate DID/WWPN combinations.
- Retry policy can create long-lived or effectively infinite retries for FLOGI, name-server PLOGI, FDMI, or FDISC. This is intentional for discovery robustness but can hide persistent fabric/configuration faults and keep timers/work active.
- RSCN payload handling stores received DMA buffers and merges payloads in-place up to `LPFC_BPL_SIZE`. The `fc_rscn_flush` token is not a normal lock across the whole walk, so callers rely on disciplined flag setting to avoid concurrent list mutation.
- EDC and RDP descriptor parsing/building is length-sensitive. The EDC path checks TLV truncation, but RDP response construction assumes `struct fc_rdp_res_frame` has enough space for all appended descriptors and updates the BPL after calculating the real length.
- Endianness is mixed across FC structures. Many fields use `cpu_to_be*()`/`be*_to_cpu()`, but comments note some structures are defined as mixed BE/LE and intentionally avoid byte swapping.
- SLI3 and SLI4 branches often share logic but use different field layouts, mailbox behavior, and support constraints. Changes must preserve both paths unless the caller has already gated by SLI revision.
- Some paths intentionally ignore or downgrade errors, such as LOGO completion failures, missing EDC descriptors falling back to RDF FPIN-only registration, and point-to-point RSCN acceptance without normal fabric rediscovery.

## Unresolved Cross-Chunk References

- `lpfc_issue_els_fdisc()`, `lpfc_cmpl_els_fdisc()`, NPIV LOGO handling, fabric IOCB queueing/abort helpers, timeout handlers, unsolicited ELS dispatch, and VMID ELS functions are declared or called here but implemented after line 8377.
- `lpfc_els_handle_rscn()` is cut off at the chunk boundary after beginning the name-server query branch. Its full behavior for GID_FT/GID_PT failures, name-server PLOGI creation, and RSCN cleanup/continuation must be read in the next chunk.
- Many discovery state-machine events invoked here (`NLP_EVT_CMPL_PLOGI`, `NLP_EVT_CMPL_PRLI`, `NLP_EVT_CMPL_ADISC`, `NLP_EVT_CMPL_LOGO`, `NLP_EVT_DEVICE_RM`, `NLP_EVT_DEVICE_RECOVERY`) depend on state-machine definitions outside this file/chunk.
- Mailbox completions referenced from this chunk, including fabric register login, VFI/VPI registration, local config link, FC register login, RDP page completions, and congestion signal configuration, are external to this line range or in other files.
- The unsolicited receive dispatcher that decides when to call `lpfc_els_rcv_rscn()`, `lpfc_els_rcv_rdp()`, `lpfc_els_rcv_lcb()`, RDF/EDC receive handling, and response helpers appears later in `lpfc_els.c` outside this chunk.


### chunk_516c53e37330_0002 lines 8378-12579

# Chunk Research: chunk_516c53e37330_0002

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_els.c`
Line range: 8378-12579

## Scope

This chunk is the latter half of the LPFC ELS implementation. It starts inside the tail of `lpfc_els_handle_rscn()` and then covers unsolicited ELS receive handlers, ELS timeout and flush logic, vendor and FPIN event reporting, unsolicited-buffer dispatch, NPIV/FDISC registration flows, fabric IOCB throttling, SLI4 ELS XRI abort cleanup, ABTS recovery, and VMID QFPA/UVEM ELS support.

The visible code is callback-heavy and state-machine-oriented. Most functions either build and issue an ELS IOCB/mailbox command, process an unsolicited ELS payload, or complete an asynchronous command by updating `lpfc_vport`, `lpfc_hba`, `lpfc_nodelist`, and queue state. The chunk depends heavily on ELS preparation/response helpers and discovery state-machine functions defined earlier in the same file or elsewhere in the driver.

## APIs And Entry Points

- RSCN tail: visible lines finish `lpfc_els_handle_rscn()`, deciding whether to issue GID_FT/GID_PT name-server queries, re-login to the NameServer, or flush queued RSCNs.
- Unsolicited ELS handlers: `lpfc_els_rcv_flogi()`, `lpfc_els_rcv_rnid()`, `lpfc_els_rcv_echo()`, `lpfc_els_rcv_lirr()`, `lpfc_els_rcv_rrq()`, `lpfc_els_rcv_rls()`, `lpfc_els_rcv_rtv()`, `lpfc_els_rcv_rpl()`, `lpfc_els_rcv_farp()`, `lpfc_els_rcv_farpr()`, `lpfc_els_rcv_fan()`, and `lpfc_els_rcv_edc()`.
- Response builders and completions: `lpfc_els_rsp_rls_acc()` builds RLS ACC after `MBX_READ_LNK_STAT`; `lpfc_els_rsp_rpl_acc()` builds RPL ACC; `lpfc_cmpl_els_qfpa()` and `lpfc_cmpl_els_uvem()` complete VMID-related ELS requests.
- RRQ issue path: `lpfc_issue_els_rrq()` sends an RRQ for an active exchange recovery qualifier; `lpfc_send_rrq()` resolves the node and checks whether the RRQ is still active.
- Timeout and flush APIs: `lpfc_els_timeout()`, `lpfc_els_timeout_handler()`, `lpfc_els_flush_cmd()`, and `lpfc_els_flush_all_cmd()`.
- Event reporting: `lpfc_send_els_failure_event()`, `lpfc_send_els_event()`, `lpfc_display_fpin_wwpn()`, and the FPIN descriptor handlers `lpfc_els_rcv_fpin_li()`, `lpfc_els_rcv_fpin_del()`, `lpfc_els_rcv_fpin_peer_cgn()`, `lpfc_els_rcv_fpin_cgn()`, plus exported `lpfc_els_rcv_fpin()`.
- Unsolicited receive dispatch: `lpfc_els_unsol_buffer()` routes decoded ELS commands to local handlers or discovery events; `lpfc_els_unsol_event()` maps unsolicited IOCB buffers and hands them to the dispatcher.
- Fabric and NPIV discovery: `lpfc_start_fdmi()`, `lpfc_do_scr_ns_plogi()`, `lpfc_cmpl_reg_new_vport()`, `lpfc_register_new_vport()`, `lpfc_cancel_all_vport_retry_delay_timer()`, `lpfc_retry_pport_discovery()`, `lpfc_fabric_login_reqd()`, `lpfc_cmpl_els_fdisc()`, `lpfc_issue_els_fdisc()`, `lpfc_cmpl_els_npiv_logo()`, and `lpfc_issue_els_npiv_logo()`.
- Fabric IOCB scheduler: `lpfc_fabric_block_timeout()`, `lpfc_unblock_fabric_iocbs()`, `lpfc_cmpl_fabric_iocb()`, `lpfc_issue_fabric_iocb()`, and abort helpers for vport, nport, and HBA fabric queues.
- SLI4 abort and recovery helpers: `lpfc_sli4_vport_delete_els_xri_aborted()`, `lpfc_sli4_els_xri_aborted()`, and `lpfc_sli_abts_recover_port()`.
- VMID helpers: `lpfc_vmid_get_cs_ctl()` is exported; local bitmap helpers manage CS_CTL allocation. `lpfc_issue_els_qfpa()` queries fabric priority ranges; `lpfc_vmid_uvem()` instantiates or deinstantiates VMID mappings with UVEM.

## Control Flow

Unsolicited ELS flow enters through `lpfc_els_unsol_event()`. It decodes IOCB completion status, BDE count, vport identity for SLI3 NPIV, and receive buffers. It then attaches one or two DMA buffers to the IOCB, calls `lpfc_els_unsol_buffer()`, and frees any buffers the handler did not consume.

`lpfc_els_unsol_buffer()` is the main dispatcher. It rejects or drops frames when there is no vport/buffer, the IOCB status is nonzero, link attention is pending, the vport is unloading, discovery is delayed for non-PLOGI commands, or the node is in device-loss. It creates a temporary `ndlp` for unknown DIDs, takes an IOCB node reference, normalizes RSCN opcodes, logs receipt, gates most commands until fabric configuration has progressed, and then switches on the ELS command. Login-related commands are passed to `lpfc_disc_state_machine()`; simple services build ACC or LS_RJT responses; FPIN is parsed without reply; RDF is accepted only from `Fabric_Cntl_DID`. The common `lsrjt` exit sends reject responses and drops new temporary nodes; a special repeated point-to-point FLOGI case can bounce the link with `lpfc_init_link()`.

Point-to-point FLOGI receive handling is special. `lpfc_els_rcv_flogi()` rejects loop-topology FLOGI, checks service parameters, compares local and remote WWPNs, assigns point-to-point DIDs, toggles `FC_PT2PT`, clears fabric/public-loop flags, stores fabric parameters, and either sends ACC immediately or defers ACC until the local FLOGI has been issued. A self-WWPN FLOGI is treated as loopback: pre-SLI4 reinitializes link, while SLI4 sets `LS_EXTERNAL_LOOPBACK` and aborts outstanding FLOGI.

Several handlers have asynchronous response flow. `lpfc_els_rcv_rls()` issues a `MBX_READ_LNK_STAT` mailbox; `lpfc_els_rsp_rls_acc()` later builds the RLS ACC from mailbox counters and sends it on the ELS ring. FDISC and vport registration are also asynchronous: `lpfc_issue_els_fdisc()` sends fabric-scheduled FDISC; `lpfc_cmpl_els_fdisc()` handles retries, fabric-login-required recovery, DID changes, VPI unregister/register, and name-server SCR login; `lpfc_register_new_vport()` issues a mailbox whose completion is `lpfc_cmpl_reg_new_vport()`.

ELS timeout flow starts with the timer callback setting `WORKER_ELS_TMO`; `lpfc_els_timeout_handler()` scans ELS `txcmplq`, skips libdfc and abort/close/FARP/FARPR/FDISC commands, decrements driver timeout counters, builds an abort list, issues aborts, kicks heartbeat timeout, and rearms the timer if commands remain. Flush flow is broader: `lpfc_els_flush_cmd()` aborts queued fabric IOCBs, aborts or cancels outstanding ELS tx completions, changes completion callbacks to link-down cleanup when needed, cancels pending txq IOCBs, and also drains pport fabric IOCBs. `lpfc_els_flush_all_cmd()` applies this per vport.

Fabric IOCBs are serialized by `fabric_iocb_count`, `fabric_iocb_list`, and `FABRIC_COMANDS_BLOCKED`. `lpfc_issue_fabric_iocb()` either wraps the command completion with `lpfc_cmpl_fabric_iocb()` and issues it immediately, or queues it. Completion can temporarily block fabric commands on fabric/NPort busy, temporary reject, or logical busy; it restores the original completion, decrements the outstanding count, and resumes queued work unless blocked. A 100 ms timer posts `WORKER_FABRIC_BLOCK_TMO`, and `lpfc_unblock_fabric_iocbs()` clears the block and resumes one queued IOCB at a time.

FPIN flow parses a multi-descriptor FPIN into per-descriptor actions. Link integrity, delivery, and peer congestion descriptors are logged and delivered upward. Congestion descriptors can be consumed by the driver's congestion-management logic: credit-stall and oversubscription alarm/warning descriptors increment congestion counters, update the congestion info page CRC, capture event frequency, and may suppress upper-layer delivery when the driver already acted.

VMID flow uses QFPA to populate fabric priority/CS_CTL ranges and UVEM to instantiate/deinstantiate VMIDs. QFPA completion copies the response, allocates `vmid_priority.vmid_range`, converts low/high ranges based on even/odd local VE IDs, repopulates `vmid_priority_range`, and marks QFPA complete. UVEM builds VEM and instantiated/deinstantiated VE descriptors; completion marks VMID in-use globally and marks a VMID registered only on successful instantiation.

## State And Data Effects

- `vport->fc_flag` is central. This chunk sets and clears `FC_PT2PT`, `FC_PT2PT_PLOGI`, `FC_FABRIC`, `FC_PUBLIC_LOOP`, `FC_DISC_DELAYED`, `FC_VPORT_NEEDS_REG_VPI`, `FC_VPORT_NEEDS_INIT_VPI`, `FC_VPORT_CVL_RCVD`, `FC_VPORT_LOGO_RCVD`, `FC_NDISC_ACTIVE`, and related discovery/load flags.
- `vport->port_state`, `fc_myDID`, `fc_prevDID`, `rcv_flogi_cnt`, fabric names, VMID flags, VMID priority ranges, VMID host UUID, and vport transport state are mutated by FLOGI, FDISC, FAN, registration, and VMID paths.
- `phba` state updated here includes `link_flag`, `hba_flag` checks, `defer_flogi_acc`, `fc_fabparam`, `fc_stat` receive/transmit counters, congestion-management fields and atomics, `fabric_iocb_count`, `fabric_iocb_list`, `bit_flags`, SLI4 SGL lists, and pport VMID state.
- `ndlp` state is used for discovery and lifetime management. The chunk changes node state with `lpfc_nlp_set_state()`, sets `NLP_FABRIC`, `NLP_LOGO_SND`, `NLP_ISSUE_LOGO`, and clears FCP-2 device bits during ABTS recovery. Many IOCB and mailbox paths take explicit `lpfc_nlp_get()` references and release them in completions or error paths.
- Hardware-facing payloads are built in DMA buffers for ACC, RRQ, FDISC, LOGO, QFPA, and UVEM. SLI3 IOCB fields and SLI4 WQE fields are both handled, especially context tags, receive OXIDs, source IDs, and response exchange IDs.
- Queue/list state includes ELS ring `txq` and `txcmplq`, IOCB `dlist` temporary abort lists, `fabric_iocb_list`, and SLI4 `lpfc_abts_els_sgl_list`/`lpfc_els_sgl_list`.
- Timers and worker event bits are used for ELS timeout, delayed discovery, retry delay, fabric blocking, and FLOGI retry.

## Dependencies

This chunk depends on earlier local ELS helpers such as `lpfc_prep_els_iocb()`, `lpfc_els_rsp_acc()`, `lpfc_els_rsp_reject()`, `lpfc_els_rsp_echo_acc()`, `lpfc_els_rsp_rnid_acc()`, `lpfc_els_clear_rrq()`, `lpfc_cmpl_els_rsp()`, `lpfc_cmpl_els_rrq()`, `lpfc_els_retry()`, `lpfc_els_free_iocb()`, `lpfc_els_chk_latt()`, `lpfc_check_sparm()`, `lpfc_plogi_confirm_nport()`, and EDC/RDF/LCB/RDP helpers from earlier chunks.

Discovery and node behavior depends on `lpfc_disc_state_machine()`, `lpfc_nlp_init()`, `lpfc_findnode_did()`, `lpfc_nlp_get()/put()`, `lpfc_check_nlp_post_devloss()`, `lpfc_unreg_rpi()`, `lpfc_cleanup_pending_mbox()`, transport vport state helpers, FDMI/NameServer login functions, and RSCN/name-server query functions.

SLI and mailbox dependencies include `lpfc_sli_issue_iocb()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_abort_iotag()`, `lpfc_sli_cancel_iocbs()`, `lpfc_phba_elsring()`, `lpfc_read_lnk_stat()`, `lpfc_reg_vpi()`, `lpfc_init_vpi()`, `lpfc_issue_init_vpi()`, `lpfc_issue_init_vfi()`, `lpfc_issue_reg_vfi()`, `lpfc_mbx_unreg_vpi()`, SLI4 RPI unregister helpers, WQE/IOCB accessors, and mailbox memory pools.

Kernel and FC stack dependencies include timers, spinlocks, atomics, lists, bitmap helpers, endian conversion, `fc_host_post_vendor_event()`, `fc_host_fpin_rcv()`, and SCSI host locks. Congestion management depends on CMF fields, FPIN descriptor definitions, TLV walking helpers, string lookup tables, and `lpfc_cgn_*` helpers.

## Risks And Invariants

- The chunk relies on balanced `ndlp` references across asynchronous IOCB/mailbox completions. Error paths frequently free IOCBs and then explicitly `lpfc_nlp_put(ndlp)`; double-put or missing put bugs would be easy when changing these paths.
- `lpfc_els_rsp_rls_acc()` clears `pmb->ctx_ndlp` and drops the mailbox-held reference before allocating/sending the response. If mailbox status is nonzero, it frees the mailbox without an obvious local `lpfc_nlp_put(ndlp)`, so the lifetime contract with mailbox failure handling must be verified in the mailbox layer or surrounding chunks.
- `lpfc_els_unsol_buffer()` can replace `ndlp` via `lpfc_plogi_confirm_nport()` after `elsiocb->ndlp` was already set. The final put is on `elsiocb->ndlp`, not necessarily the local `ndlp`; consumers must preserve that distinction.
- Deferred FLOGI ACC stores `phba->defer_flogi_acc.ndlp` with an extra reference and leaves temporary node cleanup to later deferred-ACC reset paths outside this chunk.
- The fabric IOCB scheduler intentionally notes an ordering weakness: immediate issue only checks outstanding count and blocked state, not whether `fabric_iocb_list` already has queued commands. New fabric commands can jump ahead of queued IOCBs.
- `fabric_iocb_count` has `BUG_ON()` checks for impossible counts. Incorrect callback wrapping/restoration or cancellation can panic the kernel rather than fail softly.
- ELS timeout scans and aborts under `hbalock` and sometimes `ring_lock`; the code deliberately moves work to local lists before issuing aborts. Lock ordering must be preserved.
- `lpfc_els_flush_all_cmd()` iterates vports while holding `port_list_lock` and calls the heavy `lpfc_els_flush_cmd()` for each vport. Any future changes inside flush must not introduce lock inversions with port-list management.
- Several payload builders appear to use `be32_to_cpu()` where `cpu_to_be32()` would be the more typical store direction, for example RPL/LOGO/UVEM descriptor fields. This may be intentional because constants are already big-endian encoded, but it is a cross-chunk/endian contract worth checking before reuse.
- FPIN parsing mutates the received FPIN buffer to deliver one descriptor at a time. This assumes the buffer is writable, not reused in original multi-descriptor form, and large enough for the `memcpy()` reshaping.
- VMID QFPA completion copies `len + 8` bytes into `vport->qfpa_res` using a length from the fabric response. The allocation is based on `FCELSSIZE / sizeof(*vport->qfpa_res)`, so the effective bounds depend on the response buffer contract and `LPFC_QFPA_SIZE`/`FCELSSIZE` definitions outside this chunk.
- `lpfc_sli4_vport_delete_els_xri_aborted()` sets `ndlp = sglq_entry->ndlp`, nulls the entry, then checks `ndlp->nlp_DID` in the unloading/Fabric_DID special case. The check is inside an outer `sglq_entry->ndlp` condition, so `ndlp` should be non-NULL, but any future restructuring must keep that invariant.
- `lpfc_sli_abts_recover_port()` only recovers mapped nodes, clears `NLP_FCP_2_DEVICE`, sets `NLP_ISSUE_LOGO`, and unregisters RPI. The actual LOGO/relogin recovery sequence is outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts mid-function in `lpfc_els_handle_rscn()`. The earlier RSCN accumulation, filtering, and state setup are needed to fully explain when the visible GID_FT/GID_PT and NameServer relogin branches run.
- Core ELS allocation, free, retry, ACC/RJT response formatting, FLOGI issue/defer completion, PLOGI/PRLI/ADISC/LOGO completions, and many discovery state transitions are defined before this range.
- EDC response building and `lpfc_least_capable_settings()` are partially outside this chunk; this chunk shows EDC receive parsing and configuration callout, not the full negotiation implementation.
- The worker thread paths that consume `WORKER_ELS_TMO` and `WORKER_FABRIC_BLOCK_TMO` are outside this range.
- The mailbox framework's ownership rules for `ctx_ndlp` on failed mailbox completion are not visible here.
- The full VMID lifecycle, including who calls `lpfc_issue_els_qfpa()`, `lpfc_vmid_uvem()`, `lpfc_vmid_get_cs_ctl()`, and `lpfc_reinit_vmid()`, is outside this chunk.
- The next chunk/file boundary is at the end of `lpfc_cmpl_els_uvem()`; follow-on VMID or ELS helpers, if any, are not visible in this requested range.

