# Research: sources/linux/drivers/scsi/lpfc/lpfc_hbadisc.c

## Purpose

`lpfc_hbadisc.c` is the LPFC driver's host-bus-adapter discovery and link-management core. It ties the adapter worker thread, link up/down processing, Fibre Channel and FCoE fabric discovery, node lifetime management, remote-port registration, VPI/VFI/FCFI mailbox sequencing, and discovery timeout recovery into one control plane. The file is not a standalone parser or compiler component; it is kernel driver orchestration code that converts hardware events, mailbox completions, timers, and transport callbacks into Fibre Channel discovery state transitions.

The file supports both older SLI2/SLI3 paths and SLI4/FCoE paths. SLI3 code relies on link-attention clearing, rings, ALPA loop maps, and VPI registration. SLI4/FCoE code adds FCF table scanning, FCF registration/unregistration, VFI/VPI initialization, failover policies, round-robin FCF selection, and FCoE config-region parsing.

## Important APIs And Data Structures

- `lpfc_do_work`, `lpfc_work_done`, and `lpfc_work_list_done` implement the HBA worker thread. They drain hardware attention bits, mailbox completions, slow-ring work, per-vport work flags, VMID checks, SLI4 async work, and queued `struct lpfc_work_evt` entries.
- `lpfc_workq_post_event` queues rare FC work events such as dev-loss handling, online/offline transitions, HBA reset, and fast-path management events.
- `lpfc_linkdown`, `lpfc_linkup`, `lpfc_linkdown_port`, and `lpfc_linkup_port` are the high-level link transition APIs. They block/unblock I/O, reset discovery flags, walk all vports, update transport state, clear delayed discovery, clean node state, and prepare discovery restart.
- `lpfc_mbx_cmpl_read_topology`, `lpfc_mbx_process_link_up`, `lpfc_mbx_cmpl_local_config_link`, and `lpfc_mbx_cmpl_read_sparam` are mailbox completion paths that translate firmware link/topology data into local port parameters, config-link commands, FLOGI starts, or FCF discovery starts.
- `lpfc_register_fcf`, `lpfc_mbx_cmpl_fcf_scan_read_fcf_rec`, `lpfc_mbx_cmpl_fcf_rr_read_fcf_rec`, `lpfc_mbx_cmpl_read_fcf_rec`, `lpfc_unregister_fcf_rescan`, `lpfc_unregister_fcf`, and `lpfc_unregister_unused_fcf` manage SLI4 FCoE Forwarder selection and failover.
- `lpfc_nlp_init`, `lpfc_nlp_get`, `lpfc_nlp_put`, `lpfc_nlp_set_state`, `lpfc_drop_node`, `lpfc_cleanup_node`, and the `lpfc_findnode_*` helpers manage `struct lpfc_nodelist` allocation, reference counts, state counters, list membership, RPI ownership, and lookup by DID, WWPN, or RPI.
- `lpfc_nlp_reg_node` and `lpfc_nlp_unreg_node` integrate discovered nodes with upper transports. SCSI nodes are exposed through `fc_remote_port_add`, `fc_remote_port_delete`, and role changes; NVMe nodes go through LPFC NVMe registration helpers.
- `lpfc_disc_start`, `lpfc_disc_timeout`, `lpfc_disc_timeout_handler`, `lpfc_set_disctmo`, and `lpfc_can_disctmo` control discovery progression and recovery from stuck FLOGI/FDISC, NameServer, RSCN, ADISC, PLOGI, and CLEAR_LA states.
- `lpfc_parse_fcoe_conf`, `lpfc_read_fcoe_param`, `lpfc_read_fcf_conn_tbl`, and `lpfc_get_rec_conf23` parse FCoE configuration region 23 records into VLAN, FC-MAP, and FCF connection policy state.

Key data structures used here include `struct lpfc_hba`, `struct lpfc_vport`, `struct lpfc_nodelist`, `struct lpfc_fcf_rec`, `struct lpfc_fcf_pri`, `struct fcf_record`, `LPFC_MBOXQ_t`, `MAILBOX_t`, `struct lpfc_work_evt`, `struct fc_rport`, `struct lpfc_rport_data`, `struct lpfc_sli_ring`, and several config-region FCoE record structs.

## Control Flow

The central runtime loop starts in `lpfc_do_work`. The worker sleeps on `phba->work_waitq` until `LPFC_DATA_READY` is set, then calls `lpfc_work_done`. `lpfc_work_done` snapshots and clears `phba->work_ha`, handles error, mailbox, and link attentions, runs SLI4 async and FCF rediscovery work, walks all vports to consume `work_port_events`, services slow ELS-ring events, and finally drains explicit `phba->work_list` events through `lpfc_work_list_done`.

Link up begins when `lpfc_mbx_cmpl_read_topology` receives a link-up attention. It records topology and link speed, copies the ALPA map, calls `lpfc_mbx_process_link_up`, and may initialize congestion-management or link-diagnostic data. `lpfc_mbx_process_link_up` sets topology-specific flags, calls `lpfc_linkup`, reads service parameters, then either issues `CONFIG_LINK` for FC mode or starts FCoE FCF table scanning. Non-FCoE discovery proceeds through config-link completion into `lpfc_initial_flogi` or deferred FLOGI after service parameters. FCoE discovery scans FCF records, selects/registers an FCF, and then starts fabric login.

Link down flows through `lpfc_mbx_issue_link_down` or direct `lpfc_linkdown`. It blocks SCSI I/O, clears FCF availability, clears deferred FLOGI state, marks all vports link-down, flushes RSCN/ELS activity, pushes nodes into recovery/removal through `lpfc_cleanup_rpis`, updates NVMe local/target ports, and unregisters default RPIs where appropriate.

Node discovery uses `lpfc_setup_disc_node` to find or create an `lpfc_nodelist`, mark it `NLP_NPR_2B_DISC`, and move it through the discovery state machine. `lpfc_disc_start` first attempts ADISC, then PLOGI, handles NPIV/SCSI3 VPI registration, and clears discovery timers when there is no remaining work. `lpfc_nlp_set_state` is the common state transition hook; it updates per-vport state counters and calls cleanup logic that registers or unregisters SCSI/NVMe transports when nodes enter or leave mapped/unmapped states.

Discovery timeouts are two-stage. The timer callback `lpfc_disc_timeout` only posts `WORKER_DISC_TMO` and wakes the worker. The worker calls `lpfc_disc_timeout_handler`, which examines `vport->port_state` and performs state-specific recovery: FAN timeout starts FLOGI/init-VFI, FLOGI/FDISC timeout falls back to loop-map discovery, NameServer timeout retries GID_FT up to `LPFC_MAX_NS_RETRY`, discovery-auth timeout flushes pending ELS, RSCN timeout flushes RSCN state, and CLEAR_LA/link-state mismatches force list cleanup.

FCF selection is mailbox-driven. `lpfc_mbx_cmpl_fcf_scan_read_fcf_rec` parses one non-embedded `READ_FCF_RECORD` result, filters it through the config connection list, adds eligible records to the priority/round-robin structures, chooses a best current or failover record, and recursively requests the next FCF until the table ends. At table end it registers the selected FCF, enters fast failover, or rescans/unregisters depending on FCF flags and link/dev-loss state. Round-robin FLOGI failover uses `lpfc_sli4_fcf_rr_next_proc` and `lpfc_mbx_cmpl_fcf_rr_read_fcf_rec` to move from the current FCF to another eligible FCF.

## Dependencies

This file depends heavily on Linux kernel facilities: spinlocks, timers, kthreads, wait queues, lists, krefs, mempools, PCI state checks, random numbers, endian helpers, and SCSI FC transport APIs. It includes SCSI core and FC transport headers plus LPFC-local headers for hardware definitions, SLI/SLI4 mailbox helpers, discovery state machine declarations, NVMe support, debug tracing, logging, vports, and control routines.

Important external LPFC routines called from this file include ELS operations (`lpfc_initial_flogi`, `lpfc_initial_fdisc`, `lpfc_els_disc_adisc`, `lpfc_els_disc_plogi`, `lpfc_els_abort`, `lpfc_issue_els_scr`, `lpfc_issue_els_edc`, `lpfc_issue_els_rdf`), mailbox builders/issuers (`lpfc_sli_issue_mbox`, `lpfc_read_sparam`, `lpfc_config_link`, `lpfc_reg_fcfi`, `lpfc_init_vfi`, `lpfc_init_vpi`, `lpfc_reg_vpi`, `lpfc_unreg_vpi`, `lpfc_unreg_fcfi`), SLI queue helpers, FCF helper APIs, NVMe transport helpers, FDMI/NameServer CT command helpers, and debug/logging helpers.

## Integration Points

- SCSI FC transport: `fc_remote_port_add`, `fc_remote_port_delete`, `fc_remote_port_rolechg`, `fc_host_post_event`, `fc_vport_create`, and host attributes connect driver discovery state to the kernel transport class.
- NVMe/NVMET: `lpfc_nvme_register_port`, `lpfc_nvme_unregister_port`, `lpfc_nvme_rescan_port`, `lpfc_nvme_update_localport`, and `lpfc_nvmet_*` calls keep NVMe initiator/target state aligned with FC discovery.
- Firmware mailbox interface: many callbacks in this file are installed on `LPFC_MBOXQ_t` requests. Completion ordering and `ctx_buf`/`ctx_ndlp` ownership are central to correctness.
- SLI rings and work queues: slow ELS ring events, SLI3 ring interrupt enablement, SLI4 work queues, pending IOCB cancellation, and abort paths all interact with node and link state changes.
- FCoE/FIP: FCF table reads, connection-table filtering, VLAN handling, FCF failover, and FCFI unregister/register tie the driver to FCoE fabric discovery.
- Timers and worker flags: discovery timers, delayed discovery timers, retry timers, fabric-block timers, and per-vport `work_port_events` synchronize interrupt/timer contexts with process-context work.

## Risks

- Reference counting is fragile. `struct lpfc_nodelist` references are held by work events, mailbox contexts, rport private data, NVMe registrations, and initial node ownership. Paths such as dev-loss callbacks, unregister, drop-node, and mailbox cancellation must avoid double `lpfc_nlp_put` or missed puts.
- Locking spans multiple domains: `hbalock`, `fc_nodes_list_lock`, `host_lock`, per-node locks, and ring locks. Several paths temporarily drop locks before allocations or mailbox work, so list/node state can change between checks.
- Mailbox context ownership is easy to break. Several callbacks deliberately null `ctx_buf` or `ctx_ndlp` before state-machine calls and restore or free resources later. Incorrect cleanup can produce stale callbacks, leaks, or use-after-free.
- SLI revision branches have different hardware semantics. A change that is valid for SLI4 FCoE may be wrong for SLI3 loop or clear-link-attention flows.
- FCF scan and failover state is encoded in multiple bitfields (`FCF_TS_INPROG`, `FCF_RR_INPROG`, `FCF_REDISC_FOV`, `FCF_REDISC_PEND`, `FCF_IN_USE`, `FCF_REGISTERED`). Missing one transition can leave discovery stopped, retrying the wrong FCF, or unregistering an in-use FCF.
- Discovery timer recovery intentionally continues after partial failures. That resilience means bugs may appear as delayed rediscovery, repeated FLOGI/NameServer retries, or ports stuck in `LPFC_VPORT_UNKNOWN` rather than immediate hard failures.
- Config-region parsing trusts length fields after boundary checks. Any changes there must preserve word-based TLV sizing and endian handling for firmware data.

## Test And Build Signals

- Kernel build coverage should include the LPFC driver object containing this file, with both SLI3-relevant and SLI4/FCoE code compiled. Warnings around missing prototypes, enum/bitfield types, or unused static helpers would be meaningful because this file has many cross-file callbacks.
- Runtime validation should exercise link-up and link-down events, FLOGI/FDISC discovery, NameServer registration and GID_FT/GID_PT queries, RSCN rediscovery, dev-loss timeout handling, and rport add/delete behavior.
- SLI4/FCoE-specific tests should cover FCF table empty/error responses, valid and invalid FCF records, connection-table filtering by fabric/switch/VLAN/address mode, priority and round-robin failover, dev-loss-triggered FCF unregister/rescan, and FCF rediscovery during link changes.
- Stress signals should include repeated link bounces, concurrent vport teardown, mailbox timeout/cancellation, PCI offline/error paths, and transport callbacks arriving more than once for the same rport.
- Useful observability comes from existing LPFC log IDs and debugfs discovery traces in this file, especially node state transitions, FCF scan logs, discovery timer start/cancel/timeout logs, rport add/delete traces, and mailbox completion errors.
