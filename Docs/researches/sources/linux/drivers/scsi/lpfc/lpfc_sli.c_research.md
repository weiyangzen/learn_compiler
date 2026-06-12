# Research: sources/linux/drivers/scsi/lpfc/lpfc_sli.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4381a62be38d_0001: lines 1-8786
- chunk_7e1885f844d9_0002: lines 8787-17203
- chunk_c98db3ff70bd_0003: lines 17204-22829

## Synthesized Findings

### chunk_4381a62be38d_0001 lines 1-8786

# Chunk Research: chunk_4381a62be38d_0001

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_sli.c`
Line range: 1-8786

## Scope

This chunk is the opening 8,786-line slice of the Broadcom/Emulex LPFC SLI implementation. It defines local prototypes, global SLI4 FCP WQE templates, low-level SLI4 queue accessors, SLI2/3 ring and HBQ helpers, IOCB allocation/completion routing, mailbox completion handling, SLI2/3 and SLI4 reset/setup helpers, SLI4 resource identifier allocation, RAS firmware log setup, SGL/RQ repost helpers, CMF/MI/congestion setup utilities, RX monitor ring helpers, and the beginning of `lpfc_sli4_hba_setup`.

The chunk ends mid-function at the error branch after `lpfc_sli4_alloc_resource_identifiers(phba)` inside `lpfc_sli4_hba_setup`; the rest of SLI4 HBA setup is outside this requested range.

## APIs And Data Defined

Major visible exported or externally used functions include:

- WQE template setup: `lpfc_wqe_cmd_template` initializes `lpfc_iread_cmd_template`, `lpfc_iwrite_cmd_template`, and `lpfc_icmnd_cmd_template`.
- SLI4 queue primitives: `lpfc_sli4_eq_clr_intr`, `lpfc_sli4_if6_eq_clr_intr`, `lpfc_sli4_write_eq_db`, `lpfc_sli4_if6_write_eq_db`, `lpfc_sli4_write_cq_db`, `lpfc_sli4_if6_write_cq_db`, and `lpfc_sli4_rq_put`.
- IOCB/SGL/RRQ lifecycle: `__lpfc_sli_get_iocbq`, `lpfc_sli_get_iocbq`, `lpfc_sli_release_iocbq`, `lpfc_sli_cancel_iocbs`, `lpfc_sli_next_iotag`, RRQ helpers such as `lpfc_set_rrq_active`, `lpfc_handle_rrq_active`, `lpfc_cleanup_vports_rrqs`, and active SGL helpers `__lpfc_clear_active_sglq` / `__lpfc_get_active_sglq`.
- HBQ/RQ buffer management: `lpfc_sli_hbqbuf_free_all`, `lpfc_sli_hbqbuf_add_hbqs`, `lpfc_sli_free_hbq`, `lpfc_sli_hbq_count`, `lpfc_sli_hbq_size`, and `lpfc_post_rq_buffer`.
- Mailbox/event paths: `lpfc_sli_wake_mbox_wait`, `lpfc_sli_def_mbox_cmpl`, `lpfc_sli4_unreg_rpi_cmpl_clr`, and `lpfc_sli_handle_mb_event`.
- Ring and completion dispatch: `lpfc_sli_handle_fast_ring_event`, `lpfc_sli_handle_slow_ring_event`, `lpfc_sli_abort_fcp_rings`, and `lpfc_sli_flush_io_rings`.
- Board and SLI setup: `lpfc_sli_brdready`, `lpfc_reset_barrier`, `lpfc_sli_brdkill`, `lpfc_sli_brdreset`, `lpfc_sli4_brdreset`, `lpfc_sli_brdrestart`, `lpfc_sli_chipset_init`, `lpfc_sli_config_port`, `lpfc_sli_hba_setup`, and the visible first part of `lpfc_sli4_hba_setup`.
- SLI4 resource APIs: `lpfc_sli4_get_avail_extnt_rsrc`, `lpfc_sli4_alloc_resource_identifiers`, `lpfc_sli4_dealloc_resource_identifiers`, and `lpfc_sli4_get_allocated_extnts`.
- RAS/CMF/monitoring APIs: `lpfc_ras_stop_fwlog`, `lpfc_sli4_ras_dma_free`, `lpfc_sli4_ras_fwlog_init`, `lpfc_sli4_ras_setup`, `lpfc_rx_monitor_create_ring`, `lpfc_rx_monitor_destroy_ring`, `lpfc_rx_monitor_record`, `lpfc_rx_monitor_report`, `lpfc_issue_cmf_sync_wqe`, `lpfc_config_cgn_signal`, and `lpfc_read_lds_params`.

Important static helpers in this chunk include `lpfc_sli4_wq_put`, `lpfc_sli4_mq_put`, `lpfc_sli4_eq_get`, `lpfc_sli4_cq_get`, `lpfc_sli4_process_eq`, `lpfc_sli_iocb_cmd_type`, `lpfc_complete_unsol_iocb`, `lpfc_sli_process_unsol_iocb`, `lpfc_sli_process_sol_iocb`, `lpfc_sli_sp_handle_rspiocb`, `lpfc_sli_handle_slow_ring_event_s3`, `lpfc_sli_handle_slow_ring_event_s4`, `lpfc_sli_brdready_s3`, `lpfc_sli_brdready_s4`, `lpfc_sli_brdrestart_s3`, `lpfc_sli_brdrestart_s4`, `lpfc_sli4_read_rev`, `lpfc_sli4_get_ctl_attr`, `lpfc_sli4_retrieve_pport_name`, `lpfc_sli4_arm_cqeq_intr`, `lpfc_sli4_alloc_extent`, `lpfc_sli4_dealloc_extent`, `lpfc_set_features`, `lpfc_sli4_repost_sgl_list`, `lpfc_sli4_repost_io_sgl_list`, `lpfc_cmf_setup`, `lpfc_set_host_tm`, and `lpfc_get_platform_uuid`.

## Control Flow

The early SLI4 queue path posts work by copying WQEs/MQEs/RQEs into queue memory, updating host indexes, and ringing doorbells. EQ/CQ consumption checks valid bits, uses memory barriers before acting on hardware-written entries, advances host indexes, toggles valid polarity on wrap when queue auto-valid mode is active, and writes doorbells to release or rearm entries. `lpfc_sli4_process_eq` serializes access with `queue_claimed`, limits per-pass processing by `max_proc_limit`, periodically doorbells consumed entries, and calls the later-defined `lpfc_sli4_hba_handle_eqe`.

The SLI2/3 ring path posts IOCBs by reserving ring slots, copying IOCB payloads, attaching commands with callbacks to `txcmplq`, and notifying firmware through host group pointers or chip attention registers. Fast-ring and slow-ring event handlers read response IOCBs, classify them through `lpfc_sli_iocb_cmd_type`, dispatch solicited completions through iotag lookup and `cmd_cmpl`, route unsolicited frames to ELS/CT/NVMe handlers, and treat invalid ring pointers as adapter errors.

The mailbox flow moves completed mailbox objects from `phba->sli.mboxq_cmpl` to a local list, validates the command opcode, optionally retries `MBXERR_NO_RESOURCES`, logs completion detail, and invokes each mailbox completion callback. Default completion cleanup also performs node/RPI specific follow-up, including unregistering an RPI after a successful stale `REG_LOGIN64`, marking VPI registration, handling deferred PLOGI after `UNREG_LOGIN`, and releasing node references.

Reset and setup flow splits by SLI generation through function pointers. SLI2/3 setup restarts/configures the port, maps rings, allocates VPI bitmaps, initializes HBQs, enables link-attention processing, and calls post-config initialization. SLI4 setup begins with PCI function reset, post-status check, READ_REV/VPD collection, FCoE/FIP/platform UUID detection, host time setup, optional FCoE config-region parsing, physical port/controller attribute retrieval, feature negotiation, dual dump enablement, and resource identifier allocation before the chunk ends.

Resource extent flow first asks firmware how many extents of each type are available. If extents are supported, the driver allocates VFI, VPI, RPI, and XRI extents via SLI4 CONFIG mailboxes and builds bitmaps, ID arrays, and extent block lists. If extents are not supported, it provisions contiguous IDs from READ_CONFIG base/count values. Deallocation mirrors this, sending firmware deallocation when needed and freeing local arrays/lists.

CMF/RAS/monitoring flow uses mailbox feature negotiation and DMA buffers. CMF sync WQEs are issued in managed congestion mode and completed by `lpfc_cmf_sync_cmpl`, which records firmware bandwidth changes and congestion signals. RAS firmware logging allocates an LWPD DMA block plus 64K log buffers, posts them with a low-level diagnostic mailbox, and tracks `ACTIVE`, `INACTIVE`, and `REG_INPROGRESS` state. RX monitor helpers implement a lock-protected ring buffer for timer-context CMF statistics.

## State And Data Effects

- Queue state: updates `host_index`, `hba_index`, `qe_valid`, queue counters such as `WQ_posted`, `WQ_overflow`, `RQ_buf_posted`, `EQ_processed`, and `EQ_max_eqe`, and writes EQ/CQ/WQ/RQ/MQ doorbell registers.
- IOCB state: manages `phba->lpfc_iocb_list`, `phba->iocb_cnt`, `phba->iocb_max`, `psli->iocbq_lookup`, `psli->last_iotag`, ring `txq`/`txcmplq`, `LPFC_IO_ON_TXCMPLQ`, `LPFC_DRIVER_ABORTED`, `LPFC_EXCHANGE_BUSY`, `LPFC_DELAY_MEM_FREE`, and SLI4 active SGL mappings.
- RRQ state: maintains `active_rrq_list`, node `active_rrqs_xri_bitmap`, `HBA_RRQ_ACTIVE`, timer restart times, and `lpfc_node_rrq` lifetime through `phba->rrq_pool`.
- Buffer state: tracks HBQ/RQ buffer lists and counts, returns buffers to firmware or frees them, associates unsolicited receive buffers with IOCB completions, and reposts SGL lists after resets.
- HBA state: mutates `link_state`, `hba_flag`, `link_flag`, `sli.sli_flag`, `fc_eventTag`, `link_events`, pport DID/stopped state, FCF flags, VPD revision fields, FCoE/FIP flags, SLI3 option bits, feature config booleans, and resource-ready bits in `sli4_flags`.
- Resource state: allocates/frees `rpi_bmask`, `rpi_ids`, `vpi_bmask`, `vpi_ids`, `xri_bmask`, `xri_ids`, `vfi_bmask`, `vfi_ids`, and extent block lists; computes `io_xri_start` for XRI resources.
- Congestion and RAS state: updates CMF mode/counters/bandwidth limits, congestion info DMA buffer, RX monitor ring indices, MI/CMF capability flags, RAS DMA lists, and firmware log state.

## Dependencies

This chunk depends heavily on LPFC internal headers included at the top of the file: hardware layout (`lpfc_hw.h`, `lpfc_hw4.h`), SLI/SLI4 structures (`lpfc_sli.h`, `lpfc_sli4.h`), discovery and vport types, SCSI/NVMe support, logging, debugfs, compatibility wrappers, and version constants. It also uses Linux kernel PCI, DMA, timer, spinlock, list, DMI UUID, CPU idle time, atomic, and memory-barrier APIs.

Key local or same-driver dependencies called from this chunk include mailbox builders and parsers (`lpfc_config_ring`, `lpfc_config_port`, `lpfc_sli4_config`, `lpfc_sli4_mbox_rsrc_extent`, `lpfc_request_features`, `lpfc_parse_vpd`, `lpfc_parse_fcoe_conf`), queue and reset helpers (`lpfc_sli4_post_status_check`, `lpfc_pci_function_reset`, `lpfc_sli4_queue_unset`, `lpfc_sli4_queue_destroy`), node/discovery helpers (`lpfc_findnode_did`, `lpfc_nlp_get`, `lpfc_nlp_put`, `lpfc_issue_els_plogi`, `lpfc_issue_els_rdf`), NVMe/NVMET handlers, congestion helpers, SGL posting helpers, and worker/timer functions.

Several callbacks and function pointers are central dependencies: `phba->__lpfc_sli_release_iocbq`, `phba->lpfc_sli_hbq_to_firmware`, `phba->lpfc_sli_handle_slow_ring_event`, `phba->lpfc_sli_brdready`, `phba->lpfc_sli_brdrestart`, `phba->lpfc_rampdown_queue_depth`, ring unsolicited callbacks, ring command-available callbacks, and SLI4 doorbell writer pointers. The setup of those tables is not fully visible in this chunk.

Hardware dependencies include endian-sensitive SLIM/queue memory copies, PCI config space, MMIO registers such as HA/HC/HS/CA, SLI4 interface type-specific doorbells, bootstrap/config mailboxes, DMA-coherent buffers, and firmware-defined resource extent semantics.

## Risks And Invariants

- Queue valid-bit ordering is hardware-sensitive. `lpfc_sli4_eq_get` and `lpfc_sli4_cq_get` rely on barriers after valid-bit checks to avoid consuming stale hardware-written data.
- Doorbell writes depend on queue format and interface type. Using list-format fields for ring-format queues, or programming IF type 6 DPP/index bits incorrectly, can corrupt queue producer state.
- Ring and queue functions assume specific locks. Many helpers assert or document `hbalock`, ring lock, or `sgl_list_lock`; violating those assumptions risks list corruption, duplicate completions, or use-after-free.
- `lpfc_sli_next_iotag` dynamically grows `iocbq_lookup` outside the lock, then rechecks under lock. The resize path preserves existing entries only through `last_iotag + 1`; lookup users assume nonzero tags are valid and still on `txcmplq`.
- SLI4 SGL release has special handling for exchange-busy and aborted XRIs. Releasing SGLs too early can race firmware DMA or lose the later `CQ_ABORTED_XRI` cleanup path.
- RRQ handling depends on node bitmaps and delayed RATOV timing. If an RRQ cannot be allocated after setting the bitmap, the function logs and returns error while the surrounding bitmap state must remain consistent.
- Mailbox completion validation treats unknown commands as fatal by setting `LPFC_HBA_ERROR` and invoking error attention handling. Any new mailbox opcode must be added to `lpfc_sli_chk_mbx_command`.
- Reset paths intentionally suppress error attention through `LS_IGNORE_ERATT` and directly manipulate hardware registers. Failure to restore interrupt/error state can hide real adapter errors.
- Extent allocation error paths free local arrays, but partially built extent block lists or already allocated earlier resource types must be considered by callers. Resource-ready bits are the main invariant indicating reusable provisioning across resets.
- `lpfc_sli4_get_allocated_extnts` appears to set `req_len = emb_len` and then tests `if (req_len > emb_len)`, making the non-embedded branch unreachable in the visible code. This may be intentional because the GET only returns count, but it is a chunk-local point to verify against firmware contract.
- RAS logging stop/free must wait for firmware DMA quiescence before freeing coherent buffers. The stop path uses a fixed sleep window after disabling logging.
- RX monitor reporting advances `head_idx`; reading the report drains stored entries. Callers must treat reports as destructive.
- `lpfc_sli4_hba_setup` reuses a single mailbox object for many poll-mode commands. Each builder must fully reinitialize the needed mailbox fields, or stale data can leak between setup commands.

## Unresolved Cross-Chunk References

- `lpfc_sli4_hba_setup` continues after line 8786. The remaining resource-allocation error handling and subsequent SLI4 queue, interrupt, RQ, SGL, CMF, RAS, and discovery setup are outside this chunk.
- Static prototypes near the top point to implementations outside this range, including `lpfc_sli_issue_mbox_s4`, `lpfc_sli4_els_preprocess_rspiocbq`, `lpfc_sli4_send_seq_to_ulp`, `lpfc_sli4_handle_mds_loopback`, `lpfc_sli4_fp_handle_cqe`, `lpfc_sli4_post_sgl_list`, `lpfc_sli4_hba_handle_eqe`, `lpfc_sli4_mbox_completions_pending`, `lpfc_sli4_process_missed_mbox_completions`, and `lpfc_wqe_bpl2sgl`.
- Mailbox issue wrappers and lower-level SLI4 mailbox posting are mostly outside this chunk, so the exact interaction between `MBX_POLL`, `MBX_NOWAIT`, `MBX_NOT_FINISHED`, and timeout handling must be resolved in later lines.
- Many completion callbacks invoked here are defined elsewhere, including ELS, NVMe, NVMET, FCP, discovery, and fabric abort handlers.
- SLI API table setup that installs generation-specific function pointers is outside this range, so this chunk exposes implementations but not all binding points.
- SLI4 receive-buffer assembly and later unsolicited sequence handling are only referenced here through calls such as `lpfc_sli4_handle_received_buffer`; detailed frame assembly is outside this chunk.
- Cleanup functions for RPI headers, SGL pools, IO buffers, and later XRI pool balancing are referenced or prepared for here but implemented beyond the requested range.


### chunk_7e1885f844d9_0002 lines 8787-17203

# Chunk Research: chunk_7e1885f844d9_0002

Source: `sources/linux/drivers/scsi/lpfc/lpfc_sli.c`
Line range: 8787-17203

## Scope

This chunk covers the middle of `lpfc_sli.c`: the tail of an SLI4 HBA setup path, mailbox timeout and issue paths, SLI3/SLI4 IOCB/WQE submission helpers, ring/queue initialization and teardown, abort and synchronous wait helpers, SLI3 and SLI4 interrupt/completion handling, EQ polling mode transitions, SLI4 queue allocation, and SLI4 EQ/CQ/MQ/WQ/RQ creation setup. The chunk starts inside an open function whose signature is outside this chunk and ends at the beginning of `lpfc_rq_create`.

## APIs And Entry Points

- Tail of previous SLI4 initialization function, lines 8787-9143: restores SLI4 node/RPI state, posts host data and service parameters, creates and sets up SLI4 queues, posts ELS/IO/NVMET SGLs, initializes IOCB lists, registers FCFI/MRQ, allocates IO buffers, starts timers, arms interrupts, initializes CMF/RAS, and unwinds through labeled cleanup paths.
- Mailbox timeout and mailbox issue APIs:
  - `lpfc_mbox_timeout`, `lpfc_mbox_timeout_handler`
  - `lpfc_sli4_mbox_completions_pending`, `lpfc_sli4_process_missed_mbox_completions`
  - `lpfc_sli_issue_mbox_s3`, `lpfc_sli4_async_mbox_block`, `lpfc_sli4_async_mbox_unblock`
  - `lpfc_sli4_wait_bmbx_ready`, `lpfc_sli4_post_sync_mbox`, `lpfc_sli_issue_mbox_s4`
  - `lpfc_sli_issue_mbox`, `lpfc_mbox_api_table_setup`, `lpfc_sli_issue_mbox_wait`, `lpfc_sli_mbox_sys_shutdown`
- IOCB/WQE issue and preparation APIs:
  - `__lpfc_sli_ringtx_put`, `lpfc_sli_next_iocb`
  - `__lpfc_sli_issue_iocb_s3`, `__lpfc_sli_issue_fcp_io_s3`, `__lpfc_sli_issue_fcp_io_s4`, `__lpfc_sli_issue_iocb_s4`
  - `lpfc_prep_embed_io`, `lpfc_sli_issue_fcp_io`, `__lpfc_sli_issue_iocb`, `lpfc_sli_issue_iocb`, `lpfc_sli_issue_iocb_wait`
  - SLI3/SLI4 prep pairs for ELS request/response, generic CT request, transmit sequence, and abort XRI, with public wrappers and `lpfc_sli_api_table_setup`.
- Ring, buffer, and teardown APIs:
  - `lpfc_extra_ring_setup`, `lpfc_sli4_setup`, `lpfc_sli_setup`
  - `lpfc_sli4_queue_init`, `lpfc_sli_queue_init`, `lpfc_sli_mbox_sys_flush`
  - `lpfc_sli_host_down`, `lpfc_sli_hba_down`
  - `lpfc_sli_pcimem_bcopy`, `lpfc_sli_bemem_bcopy`
  - `lpfc_sli_ringpostbuf_put`, `lpfc_sli_get_buffer_tag`, `lpfc_sli_ring_taggedbuf_get`, `lpfc_sli_ringpostbuf_get`
- Abort and FCP filtering APIs:
  - `lpfc_sli_abort_els_cmpl`, `lpfc_ignore_els_cmpl`, `lpfc_sli_issue_abort_iotag`, `lpfc_sli_hba_iocb_abort`
  - `lpfc_sli_validate_fcp_iocb_for_abort`, `lpfc_sli_validate_fcp_iocb`, `lpfc_sli_sum_iocb`, `lpfc_sli_abort_fcp_cmpl`, `lpfc_sli_abort_iocb`, `lpfc_sli_abort_taskmgmt`
- Error attention and interrupt APIs:
  - `lpfc_sli_eratt_read`, `lpfc_sli4_eratt_read`, `lpfc_sli_check_eratt`, `lpfc_intr_state_check`
  - SLI3 handlers: `lpfc_sli_sp_intr_handler`, `lpfc_sli_fp_intr_handler`, `lpfc_sli_intr_handler`
  - SLI4 handlers: `lpfc_sli4_hba_intr_handler`, `lpfc_sli4_hba_intr_handler_th`, `lpfc_sli4_intr_handler`
- SLI4 CQ/EQ processing APIs:
  - `lpfc_sli4_els_xri_abort_event_proc`, `lpfc_sli4_els_preprocess_rspiocbq`, `lpfc_cq_event_setup`
  - slow path: `lpfc_sli4_sp_handle_async_event`, `lpfc_sli4_sp_handle_mbox_event`, `lpfc_sli4_sp_handle_mcqe`, `lpfc_sli4_sp_handle_els_wcqe`, `lpfc_sli4_sp_handle_rel_wcqe`, `lpfc_sli4_sp_handle_abort_xri_wcqe`, `lpfc_sli4_sp_handle_rcqe`, `lpfc_sli4_sp_handle_cqe`, `lpfc_sli4_sp_handle_eqe`, `__lpfc_sli4_sp_process_cq`
  - shared CQ loop: `__lpfc_sli4_process_cq`
  - fast path: `lpfc_sli4_fp_handle_fcp_wcqe`, `lpfc_sli4_fp_handle_rel_wcqe`, `lpfc_sli4_nvmet_handle_rcqe`, `lpfc_sli4_fp_handle_cqe`, `__lpfc_sli4_hba_process_cq`, `lpfc_sli4_hba_handle_eqe`
- EQ polling and queue creation APIs:
  - `lpfc_sli4_poll_eq`, `lpfc_sli4_poll_hbtimer`, `lpfc_sli4_start_polling`, `lpfc_sli4_stop_polling`, `lpfc_sli4_cleanup_poll_list`
  - `lpfc_sli4_queue_free`, `lpfc_sli4_queue_alloc`
  - `lpfc_modify_hba_eq_delay`, `lpfc_eq_create`, `lpfc_cq_create`, `lpfc_cq_create_set`, `lpfc_mq_create_fb_init`, `lpfc_mq_create`, `lpfc_wq_create`, and the opening of `lpfc_rq_create`.

## Control Flow

The initialization tail is a sequential hardware bring-up pipeline. It posts configuration mailbox commands, reads service parameters, creates queue objects, creates firmware queue contexts, initializes ring lists, updates and reposts SGL/XRI resources, optionally configures NVMET MRQs, registers FCFI/MRQs, allocates IO buffers, clears the asynchronous mailbox block, posts receive buffers, starts watchdog and polling timers, moves link state to `LPFC_LINK_DOWN`, arms CQ/EQ interrupts, initializes CMF/RAS, and finally sets `HBA_SETUP`. Every failure path jumps to a precise cleanup label that unwinds IO buffers, queue firmware state, IOCB lists, queue allocations, timers, and the mailbox object.

Mailbox control is split by SLI revision. SLI3 uses host/SLIM mailbox memory, `LPFC_SLI_MBOX_ACTIVE`, optional timer arming for `MBX_NOWAIT`, and direct polling for `MBX_POLL`. SLI4 uses a bootstrap mailbox while interrupts are disabled and an MQ/CQ path while interrupts are enabled. SLI4 mailbox completion handling releases the mailbox token, handles heartbeat completions immediately, queues normal completions to the worker, and posts the next async mailbox after completion. Timeout flow first processes missed SLI4 mailbox completions, then marks `MBX_TMO_ERR`, clears active SLI state, sets `LPFC_LINK_UNKNOWN`, and resets the HBA.

IOCB/WQE submission is dispatched through function pointers selected by `lpfc_mbox_api_table_setup` and `lpfc_sli_api_table_setup`. SLI3 submission holds `hbalock`, drains queued IOCBs before the caller's IOCB, writes command rings, and queues or rejects when the ring is busy. SLI4 submission prepares WQEs, chooses an FCP or ELS WQ/ring, obtains ELS SGLs or active SGLs as needed, converts BPLs to SGLs, posts to the WQ, and moves the command to `txcmplq`.

Abort control marks original commands with `LPFC_DRIVER_ABORTED`, allocates a new IOCBQ for the abort WQE/IOCB, selects IA behavior based on unloading/link/loopback state, submits the abort on the same SLI4 hardware queue as the original IO, and restores state/releases the abort IOCBQ if submission fails. FCP abort helpers scan outstanding IOCB lookup state and task-management paths use synchronous wait behavior.

Interrupt and completion control divides SLI3 register-attention handling from SLI4 EQ/CQ handling. SLI3 handlers read HA/HC, mask and clear attention bits, process mailbox completions, post work to the worker thread, and process fast-path FCP rings directly. SLI4 interrupt handlers process EQEs, map EQE resource IDs to CQs, schedule fast or slow CQ work, and let `__lpfc_sli4_process_cq` drain CQEs with periodic doorbell writes and optional delayed rescheduling under high load.

SLI4 CQ handlers dispatch by CQE code. Mailbox MCQEs go to mailbox or async event handling. Slow WCQEs queue ELS completions to worker-owned lists. Receive CQEs release RQ entries, pull posted buffers, and either queue frames for worker processing, handle MDS loopback immediately, or account/drop errors. Fast WCQEs complete FCP/NVME work directly and release WQs; NVMET receive CQEs validate FCP command frames and call NVMET unsolicited receive handling.

Queue creation is mailbox-driven. Host-side queue memory is allocated with DMA-coherent pages, then `EQ_CREATE`, `CQ_CREATE`, `CREATE_CQ_SET`, `MQ_CREATE_EXT`/fallback `MQ_CREATE`, and `WQ_CREATE` configure firmware contexts. Created queues are linked into parent child lists and filled with queue IDs, type/subtype, association IDs, doorbell addresses, DPP state, notification intervals, and processing limits.

## State And Data Structures

- Global HBA state: `phba->link_state`, `phba->hba_flag`, `phba->bit_flags`, `phba->link_flag`, `phba->work_ha`, `phba->work_hs`, `phba->work_status`, `phba->last_completion_time`, `phba->cfg_*` tuning fields.
- SLI state: `phba->sli.sli_flag`, `mbox_active`, `mboxq`, `mboxq_cmpl`, `slistat`, `iocbq_lookup`, SLI3 rings, and SLI4 function-pointer dispatch tables.
- Mailbox state: `LPFC_SLI_MBOX_ACTIVE`, `LPFC_SLI_ASYNC_MBX_BLK`, `LPFC_MBX_WAKE`, `LPFC_MBX_IMED_UNREG`, mailbox completion callbacks, extension buffers, and bootstrap mailbox DMA memory.
- Ring/IOCB state: `txq`, `txcmplq`, `iocb_continueq`, `postbufq`, `ring_lock`, `LPFC_STOP_IOCB_EVENT`, `LPFC_DEFERRED_RING_EVENT`, `LPFC_IO_ON_TXCMPLQ`, `LPFC_DRIVER_ABORTED`, `LPFC_EXCHANGE_BUSY`, FCP/NVME/ELS command flags, XRI and WQ index fields.
- SLI4 queue state: EQ/CQ/WQ/MQ/RQ `queue_id`, `assoc_qid`, `assoc_qp`, `host_index`, `hba_index`, `queue_claimed`, `qe_valid`, `q_flag`, `poll_mode`, `mode`, `notify_interval`, `max_proc_limit`, page lists, child lists, CPU/workqueue bindings, DPP and doorbell mappings.
- Receive buffer state: HBQ/RQ buffer lists, posted/received/no-buffer counters, header/data RQs, NVMET MRQ header/data queues, and CQ event wrappers for worker queues.
- Timers and work: mailbox timeout, heartbeat, ELS timeout, error-attention polling, EQ delay work, idle stat heartbeat, CPU hotplug polling timer, CQ immediate/delayed work items, worker event flags.

## Dependencies

- Kernel primitives: spinlocks, local BH disable/enable, timers, wait queues/completions, workqueues, RCU lists, atomic/per-CPU access, DMA coherent allocation, PCI MMIO reads/writes, memory barriers, IRQ return contracts, and FC transport vendor events.
- LPFC-local helpers outside this chunk include mailbox builders, queue doorbell helpers, SGL/XRI management, IOCB allocation/release, WQE preparation, ring update helpers, FCP/NVME/NVMET completion callbacks, discovery and ELS/CT handlers, HBA reset/recovery helpers, RAS/CMF setup, receive buffer posting, and debug/log helpers.
- Hardware/firmware contracts are encoded through mailbox opcodes, CQE/WCQE/RCQE formats, bitfield accessor macros, SLI3 ring registers, SLI4 bootstrap mailbox registers, SLI4 EQ/CQ/WQ/MQ/RQ contexts, DUA/DPP BAR doorbell mappings, and SLI interface type/version capability fields.
- Public state from other files is required for structures such as `struct lpfc_hba`, `struct lpfc_sli`, `struct lpfc_queue`, `struct lpfc_iocbq`, `struct lpfc_io_buf`, `struct lpfc_nodelist`, mailbox unions, WQE/CQE bitfields, FC frame headers, and NVMET target state.

## Risks And Edge Cases

- The chunk has dense lock coupling. SLI3 paths generally require `hbalock`; SLI4 WQ paths require per-ring `ring_lock`, sometimes while the caller already holds `hbalock`. Incorrect lock ordering around aborts, host down, CQ processing, or mailbox completion could deadlock.
- Mailbox ownership is single-token. Races are explicitly handled between timeout, interrupt completion, missed completion processing, shutdown flush, and synchronous wait. Regressions could double-complete a mailbox, leak a mailbox, or post a second mailbox while `LPFC_SLI_MBOX_ACTIVE` is still set.
- SLI4 missed mailbox completion handling temporarily disables/clears EQ interrupt state and drains the associated EQ. Wrong CQ/EQ association or rearm behavior could turn a real completion into a false timeout and trigger HBA reset.
- Synchronous IOCB and mailbox waits transfer resource ownership on timeout. Callers must not free timed-out IOCB/mailbox resources; completion callbacks may still run later and clean them up.
- Abort paths rely on original command flags and WQ affinity. Losing `hba_wqidx`, `LPFC_USE_FCPWQIDX`, XRI tags, or IA selection can abort the wrong exchange or fail to release node references after XB completions.
- CQ processing uses `queue_claimed`, `notify_interval`, `max_proc_limit`, and delayed rescheduling to balance interrupt load. Changes here can cause lost doorbells, repeated rescheduling, high interrupt rate, or CQ starvation.
- Receive queue handling assumes buffer accounting stays in sync with firmware RQ release events. Missing buffer-list entries, DMA failures without IV, or incorrect NVMET CQ index calculation can leak buffers, drop frames, or misroute unsolicited FCP commands.
- Queue creation accepts only specific queue depths and hardware capability versions. Unsupported page sizes, invalid queue IDs, failed DPP/BAR mappings, or mailbox subheader errors produce partial queue state that must be unwound by later setup/cleanup code.
- The SLI4 WQ create path allocates `wq->pring` after firmware WQ creation. A failure after firmware success returns an error with firmware-side state already created, so callers must destroy/unset queues correctly.
- The chunk starts and ends inside larger setup/create flows; cleanup correctness depends on adjacent code outside this chunk.

## Unresolved Cross-Chunk References

- The signature and initial logic of the initialization function ending at line 9143 are in the previous chunk. This chunk shows its cleanup labels and most of its SLI4 setup body but not its entry conditions or local variable declarations.
- `lpfc_rq_create` begins at line 17193 and continues beyond this chunk. Its mailbox request construction, queue state initialization, and error unwinding are unresolved here.
- Core queue primitives such as `lpfc_sli4_process_eq`, `lpfc_sli4_cq_get`, `__lpfc_sli4_consume_cqe`, `lpfc_sli4_wq_put`, `lpfc_sli4_mq_release`, `lpfc_sli4_rq_release`, and queue destroy/unset routines are referenced but not defined in this slice.
- Common completion handlers and external subsystems are referenced but defined elsewhere: ELS/CT unsolicited handlers, discovery cleanup, fabric abort, FCP/NVME/NVMET completion paths, node reference management, CMF/RAS setup, HBA reset, mailbox builder/completion routines, and SGL/XRI allocation/repost helpers.
- Structure definitions and bitfield macros for mailbox, IOCB, WQE, CQE, EQE, RCQE, queue, HBA, vport, node, and NVMET state are outside this chunk and are necessary to fully validate field-level semantics.


### chunk_c98db3ff70bd_0003 lines 17204-22829

# Chunk Research: chunk_c98db3ff70bd_0003

Source: `sources/linux/drivers/scsi/lpfc/lpfc_sli.c` lines 17204-22829.

## Scope

This chunk starts inside `lpfc_rq_create()` after its local declarations and covers the tail of SLI4 receive queue creation, MRQ creation, SLI4 queue destruction, SGL/XRI/RPI/FCF/object mailbox helpers, unsolicited receive sequence assembly and abort handling, ELS transmit draining, WQE issue/preparation, multi-XRI free-pool balancing, and per-HDWQ auxiliary DMA buffer pools.

## APIs and Responsibilities

- `lpfc_rq_create()` visible tail configures and creates one header RQ and one data RQ with `LPFC_MBOX_OPCODE_FCOE_RQ_CREATE`, validates mailbox subheader status, assigns queue IDs and queue metadata, maps DUA doorbells when enabled, and links both RQs onto the parent CQ child list.
- `lpfc_mrq_create()` creates multiple NVMET header/data RQ pairs in one non-embedded version-2 RQ_CREATE mailbox, using `phba->cfg_nvmet_mrq`, contiguous queue IDs from the response base, and per-CQ associations.
- `lpfc_eq_destroy()`, `lpfc_cq_destroy()`, `lpfc_mq_destroy()`, `lpfc_wq_destroy()`, and `lpfc_rq_destroy()` issue the appropriate destroy mailbox commands when SLI is active, then remove local queue list links. `lpfc_wq_destroy()` also frees `wq->pring`; `lpfc_rq_destroy()` destroys header and data RQs as a pair.
- `lpfc_sli4_post_sgl()`, `lpfc_sli4_post_sgl_list()`, `lpfc_sli4_post_io_sgl_block()`, and `lpfc_sli4_post_io_sgl_list()` post SGL page mappings to firmware, selecting embedded single-XRI posting or non-embedded block posting based on contiguity and block size.
- XRI helpers `lpfc_sli4_next_xritag()`, `lpfc_sli4_free_xri()`, and internal `lpfc_sli4_alloc_xri()` / `__lpfc_sli4_free_xri()` maintain `xri_bmask` and `xri_used` under `hbalock`.
- Receive-frame helpers validate FC headers, map frames to vports, manage partial sequence lists, free timed-out receive buffers, handle BA_ABTS aborts, build BLS abort responses, and deliver complete sequences to ULP handlers.
- RPI helpers `lpfc_sli4_post_all_rpi_hdrs()`, `lpfc_sli4_post_rpi_hdr()`, `lpfc_sli4_alloc_rpi()`, `lpfc_sli4_free_rpi()`, `lpfc_sli4_remove_rpis()`, `lpfc_sli4_resume_rpi()`, and `lpfc_sli4_init_vpi()` maintain RPI bitmap/header resources and issue mailbox commands for RPI/VPI state.
- FCF helpers add, build, scan/read, round-robin select, clear, rediscover, and fail through FCF records. These APIs coordinate `phba->fcf` masks/lists/flags and asynchronous mailbox completion callbacks.
- Region/object helpers read configuration region 23 for link-disabled state, write firmware objects via WRITE_OBJECT, and read small firmware objects via READ_OBJECT.
- `lpfc_cleanup_pending_mbox()` removes or neuters pending REG_LOGIN/REG_VPI mailboxes for a vport, including queued, active, and completion-pending commands.
- `lpfc_drain_txq()` retries deferred ELS/MDS-loopback IOCBs from a ring txq and locally cancels IOCBs that fail to issue.
- `lpfc_wqe_bpl2sgl()` converts IOCB BPL/BDE payload descriptions into SLI4 SGEs for ELS/GEN/FCP target style WQEs.
- `lpfc_sli4_issue_wqe()` selects the correct work queue path for NVME LS, NVME/FCP/CMF, and NVMET commands, posts the WQE, attaches the command to the transmit completion queue, and polls the EQ.
- `lpfc_sli4_issue_abort_iotag()` builds an abort WQE for an in-flight SCSI/NVME IO and issues it on the same HDWQ as the original command.
- Multi-XRI pool functions rebalance IO buffers between private, public, and expedite pools and serve `lpfc_get_io_buf()` allocation requests.
- Per-HDWQ auxiliary pool APIs allocate, return, and free extra SGL chunks and FCP command/response buffers.
- `lpfc_sli_prep_wqe()` finalizes common WQE fields for ELS requests/responses, GEN requests, sequence transmit, BLS responses, and already-prepared command classes.

## Control Flow

- Queue creation follows mailbox setup, request field population, page address population, synchronous mailbox issue, subheader validation, queue metadata initialization, and child-list insertion. Error paths jump to mailbox cleanup and often leave already-created firmware queues for higher-level cleanup.
- Queue destruction skips firmware mailbox work when `LPFC_SLI_ACTIVE` is clear but still removes local list entries. Active destruction uses synchronous polling and logs mailbox status/add_status failures.
- SGL block posting groups entries by contiguous `sli4_xritag`. Non-contiguous singleton tail entries fall back to `lpfc_sli4_post_sgl()`. All posted buffers are moved to a local NVME list and then replenished through `lpfc_io_buf_replenish()`.
- Receive processing in `lpfc_sli4_handle_received_buffer()` first routes MDS/diagnostic loopback frames, validates FC R_CTL/type, extracts FCFI, maps DID/VFI/FCFI to a vport, handles unregistered VPI/PT2PT exceptions, diverts BA_ABTS to abort logic, inserts normal frames into a per-vport ordered partial sequence, and sends complete sequences to ULP.
- BA_ABTS handling copies the header before freeing the buffer, aborts partial lower-layer sequences or ULP-owned CT sequences when needed, notifies NVMET separately, or sends BA_ACC/BA_RJT through `lpfc_sli4_seq_abort_rsp()`.
- FCF round-robin selection scans `fcf_rr_bmask` from the current record, skips current/failed entries, and repopulates the mask by lower priority levels when exhausted.
- `lpfc_drain_txq()` repeatedly removes IOCBs under `ring_lock`, attempts issue through `__lpfc_sli_issue_iocb()`, accumulates hard failures on a completion list, stops on busy or empty queue, and cancels failures after releasing the ring.
- `lpfc_get_io_buf()` either uses multi-XRI private/public/expedite pools or the legacy get/put IO buffer lists, preserving an expedite reserve unless explicitly requested.

## State and Data Ownership

- Queue objects updated here include `queue_id`, `type`, `assoc_qid`, `subtype`, `host_index`, `hba_index`, `notify_interval`, `db_format`, `db_regaddr`, `list`, and `pring`.
- Mailbox objects come from `phba->mbox_mem_pool`; embedded mailbox users generally call `mempool_free()`, while non-embedded SLI4 config paths use `lpfc_sli4_mbox_cmd_free()` or `lpfc_mbox_rsrc_cleanup()`.
- `lpfc_sli4_post_sgl()` and object write paths intentionally avoid freeing timed-out interrupt-enabled mailboxes so timeout ownership remains with mailbox timeout handling.
- Receive buffers move between hardware completion ownership, `vport->rcv_buffer_list`, per-sequence `dbuf.list`, ULP IOCB wrappers, and `lpfc_in_buf_free()`. The head sequence buffer owns the ordered list of remaining frame data buffers.
- XRI/RPI allocation state is tracked by bitmaps and counters under `phba->hbalock`: `xri_bmask`, `rpi_bmask`, `xri_used`, `rpi_used`, `rpi_count`, and `next_rpi`.
- Multi-XRI allocation state is split per HDWQ into `p_multixri_pool->pvt_pool`, `pbl_pool`, `rrb_next_hwqid`, `xri_limit`, watermarks, and optional statistics; locks are per pool.
- Per-HDWQ SGL and command/response auxiliary resources live on `hdwq->sgl_list` and `hdwq->cmd_rsp_buf_list`, with temporary ownership moved to `lpfc_io_buf` lists until `lpfc_release_io_buf()` returns them.
- FCF state spans `phba->fcf.fcf_rr_bmask`, `fcf_pri_list`, `fcf_pri[]`, `current_rec`, discovery flags, event tags, and eligible counts.

## Dependencies

- Mailbox construction/issue helpers: `lpfc_sli4_config()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, `lpfc_sli4_mbox_cmd_free()`, `lpfc_mbox_rsrc_cleanup()`, `lpfc_mbox_tmo_val()`, and many mailbox-specific builders/completions defined outside this chunk.
- Hardware bitfield macros and constants: `bf_set()`, `bf_get()`, queue create/destroy opcodes, CQE/RCQE/WQE field macros, R_CTL/type constants, FCF flags, status/add_status values, and SLI revision/interface constants.
- Buffer/list helpers: Linux list APIs, `list_remove_head()`, `list_get_first()`, `lpfc_in_buf_free()`, `lpfc_io_buf_replenish()`, DMA pool APIs, and `lpfc_mbuf_alloc/free()`.
- Node/vport/discovery helpers: `lpfc_findnode_did()`, `lpfc_nlp_init()`, `lpfc_enqueue_node()`, `lpfc_nlp_get/put()`, `lpfc_create_vport_work_array()`, `lpfc_destroy_vport_work_array()`, `lpfc_complete_unsol_iocb()`, and FCF discovery callbacks.
- Protocol helpers: FC header parsing macros, CT/NVMET unsolicited abort handlers, RRQ helpers, link state helpers, and ELS/FCP/NVME completion infrastructure.

## Risks and Edge Cases

- The chunk begins mid-`lpfc_rq_create()`; visible code relies on earlier initialization of `rq_create`, `mbox`, `length`, `shdr`, `status`, and `hw_page_size`.
- `lpfc_cq_destroy()` reads the subheader through `mbox->u.mqe.un.wq_create.header.cfg_shdr` after issuing a CQ_DESTROY mailbox. This may be intentional union overlay reuse, but it is a fragile cross-union access worth checking against struct layout.
- `lpfc_sli4_post_sgl()` logs mailbox failures but always returns `0`; callers treating nonzero as failure will mark failed SGL posts successful.
- `lpfc_sli4_seq_abort_rsp()` sets `xmit_bls_rsp64_oxid` twice, first to `oxid` and then to `rxid`; likely one assignment should target RXID. This is a visible correctness risk for BA_ACC/BA_RJT construction.
- Several functions index `phba->sli4_hba.hdwq[hwqid]` before validating `hwqid` bounds; `if (!qp)` checks cannot catch out-of-range array access.
- `lpfc_read_object()` copies `byte_cnt` bytes from an LPFC_BPL_SIZE buffer into `datap` without rechecking that the returned actual length is no larger than the caller's `datasz` or the allocated buffer length.
- `lpfc_sli_read_link_ste()` uses byte offsets from region data to skip TLVs; malformed lengths could move `offset` beyond `data_size` before subsequent indexed reads.
- Receive sequence cleanup/abort paths must preserve exact buffer ownership. In `lpfc_sli4_abort_partial_seq()`, data buffers in a matching sequence are freed, but the sequence head list linkage/header handling depends on the caller and surrounding receive-list conventions.
- Pool rebalancing uses multiple locks and `spin_trylock`; missed moves are tolerated, but count/list consistency depends on every allocation/release path using the matching pool lock.
- Several mailbox paths submit asynchronously and transfer ownership to completion handlers; immediate cleanup on `MBX_NOT_FINISHED` must remain consistent with each completion's expected resource release.

## Unresolved Cross-Chunk References

- The start of `lpfc_rq_create()` and all queue allocation/setup callers are outside this chunk, including the guarantees for page lists, `buffer_tag`, and cleanup after partial RQ creation failures.
- Definitions of mailbox structures, bitfield macros, queue object fields, `lpfc_sli4_config()`, and mailbox issue semantics are outside this chunk.
- Completion handlers for FCF reads, mailbox defaults, timeout processing, CT/NVMET abort handling, and ULP unsolicited IOCB handling are referenced but not defined here.
- The allocation and initialization of `p_multixri_pool`, `epd_pool`, IO buffer lists, HDWQ locks, and auxiliary DMA pools are outside this chunk.
- The exact semantics of `lpfc_sli4_poll_eq()`, WQ/CQ/EQ doorbell writes, and transmit completion queue handling are defined elsewhere.
- The next function after line 22829 is outside this chunk; any subsequent WQE preparation fields or callers that rely on the final default CQ ID setting are not visible here.

