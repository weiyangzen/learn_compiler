# Research: sources/linux/drivers/scsi/lpfc/lpfc_ct.c

## Purpose

`lpfc_ct.c` implements Fibre Channel Common Transport (CT) support for the Emulex/Broadcom `lpfc` SCSI host adapter driver. Its main responsibilities are building and issuing CT requests, handling CT completions, parsing name-server responses, rejecting unsupported unsolicited management CT requests, maintaining FDMI registrations, and sending VMID application-server CT commands.

The file is part of the `lpfc` driver object list as `lpfc_ct.o`, so it is compiled into the driver when `CONFIG_SCSI_LPFC` builds. It is not a standalone subsystem; it is the CT command engine used by discovery, fabric registration, FDMI, VMID, BSG unsolicited CT handling, and delayed discovery recovery.

## Important APIs and Data Structures

Externally visible APIs from this file include:

- `lpfc_ct_unsol_event`: handles unsolicited CT IOCBs from the ELS/CT ring, dispatching management MIB requests locally and forwarding other unsolicited CT traffic to BSG.
- `lpfc_ct_handle_unsol_abort`: delegates CT unsolicited abort handling to the BSG path.
- `lpfc_ct_free_iocb`: releases CT IOCB-owned request, response, BPL DMA buffers, then releases the IOCB.
- `lpfc_find_vport_by_did`: finds a virtual port on the HBA by local destination ID under `port_list_lock`.
- `lpfc_get_gidft_type`: extracts and validates the FC4 type from a pending GID_FT request.
- `lpfc_ns_cmd`: builds and sends directory name-server CT requests such as `GID_FT`, `GID_PT`, `GFF_ID`, `GFT_ID`, registration requests, and `DA_ID`.
- `lpfc_fdmi_cmd`: builds and sends FDMI management CT requests.
- `lpfc_fdmi_change_check`: detects FDMI-relevant runtime changes, especially host name and discovered port count changes, and reissues FDMI updates.
- `lpfc_vport_symbolic_port_name` and `lpfc_vport_symbolic_node_name`: format symbolic names for name-server and FDMI registration.
- `lpfc_delayed_disc_tmo` and `lpfc_delayed_disc_timeout_handler`: bridge a delayed discovery timer into worker-thread discovery processing.
- `lpfc_decode_firmware_rev`: formats firmware revisions from VPD/SLI state.
- `lpfc_vmid_cmd`: builds and sends VMID application-server CT commands.

Core data structures are shared with the rest of the driver:

- `struct lpfc_sli_ct_request` is the CT request/response payload container. This file fills the CT preamble, `FsType`, `FsSubType`, command code, command-specific union fields, and response size.
- `struct lpfc_dmabuf` represents DMA-backed command, response, and buffer pointer list allocations. CT commands generally own a command buffer, a BPL buffer, and one or more response buffers.
- `struct ulp_bde64` and `struct ulp_bde64_le` describe DMA buffer entries placed in the BPL for SLI command submission.
- `struct lpfc_iocbq` carries the CT command through the SLI layer. This file stores DMA buffer ownership, completion callbacks, retry counts, event tags, vport pointers, and held node references in the IOCB.
- `struct lpfc_vport`, `struct lpfc_hba`, and `struct lpfc_nodelist` provide fabric state, port identity, configuration, node references, flags, locks, and SLI revision-specific state.
- FDMI payload structures such as `struct lpfc_fdmi_reg_hba`, `struct lpfc_fdmi_reg_portattr`, `struct lpfc_fdmi_attr_block`, and attribute-specific records are populated through helper emitters.
- VMID structures such as `struct lpfc_vmid`, `struct lpfc_vmid_rapp_ident_list`, `struct lpfc_vmid_dapp_ident_list`, and `struct app_id_object` are used for registering, deregistering, and updating VMID application IDs.

The file also defines FC-GS FDMI speed bit constants and two FDMI attribute jump tables:

- `lpfc_fdmi_hba_action[]` maps HBA attribute mask bits to RHBA/RHAT attribute builders.
- `lpfc_fdmi_port_action[]` maps port attribute mask bits to RPA/RPRT attribute builders, including Smart SAN and vendor MI attributes.

## Control Flow

The generic outbound CT path starts with a caller-specific builder such as `lpfc_ns_cmd`, `lpfc_fdmi_cmd`, or `lpfc_vmid_cmd`. These functions allocate DMA buffers, initialize a CT request preamble, write command-specific payload fields, set the first BDE to the command payload, choose a completion callback, and call `lpfc_ct_cmd`. `lpfc_ct_cmd` allocates one or more response buffers with `lpfc_alloc_ct_rsp`, appends response BDEs after the command BDE, and calls `lpfc_gen_req`. `lpfc_gen_req` allocates an IOCB, stores buffer ownership and callback state, prepares a GEN_REQUEST for SLI-3 or SLI-4 through `lpfc_sli_prep_gen_req`, holds the destination node with `lpfc_nlp_get`, and submits the IOCB on `LPFC_ELS_RING`.

Name-server completions are split by command. `lpfc_cmpl_ct_cmd_gid_ft` and `lpfc_cmpl_ct_cmd_gid_pt` validate the request event tag, handle unloading and link-attention races, retry selected failures up to `LPFC_MAX_NS_RETRY`, and parse successful responses with `lpfc_ns_rsp`. `lpfc_ns_rsp` walks one or more response DMA buffers, extracts DIDs from the name-server payload, filters local vports through `lpfc_find_vport_by_did`, and calls `lpfc_prep_node_fc4type` or NVMET recovery logic. Discovery counters such as `gidft_inp`, `num_disc_nodes`, and `fc_ns_retry` are updated so discovery can continue through `lpfc_disc_start`.

The `GFF_ID` and `GFT_ID` completion paths refine per-node FC4 knowledge. `lpfc_cmpl_ct_cmd_gff_id` reads target/initiator feature bits and skips pure initiator ports; otherwise it creates or updates discovery nodes and drives discovery completion when outstanding queries drain. `lpfc_cmpl_ct_cmd_gft_id` reads FCP and NVMe type bitmaps, updates `ndlp->nlp_fc4_type`, advances a node from registered login to PRLI when a usable FC4 type is known, or logs out and moves the node back to NPR when no supported FC4 type remains.

Generic registration completions are handled by `lpfc_cmpl_ct` and small wrappers for `RFT_ID`, `RNN_ID`, `RSPN_ID`, `RSNN_NN`, `RSPNI_PNI`, `DA_ID`, and `RFF_ID`. The wrappers mark successful CT registration flags on the vport, then call the common completion. The common handler logs status, retries retryable name-server failures, wakes any synchronous `DA_ID` waiter, clears `NLP_WAIT_FOR_DA_ID`, and releases CT resources and the node reference.

The unsolicited inbound CT path begins at `lpfc_ct_unsol_event`. It detaches DMA buffer pointers from the IOCB, handles buffer-shortage statuses, checks BDE count, and inspects the CT preamble. Management-service MIB requests are rejected locally through `lpfc_ct_handle_mibreq` and `lpfc_ct_reject_event`, which builds a CT `FS_RJT` response and transmits it with `lpfc_sli_prep_xmit_seq64`. Other unsolicited CT requests are offered to `lpfc_bsg_ct_unsol_event`. After dispatch, HBQ or ring-posted receive buffers are logged through `lpfc_ct_unsol_buffer`, freed, and replenished as needed.

FDMI flow is table-driven and sequenced. `lpfc_fdmi_cmd` builds FDMI CT requests according to the command code and selected mask. For RHBA/RHAT it emits HBA identity, optional registered port list, and HBA attributes from `lpfc_fdmi_hba_action[]`. For RPA/RPRT it emits port identity and port attributes from `lpfc_fdmi_port_action[]`. Delete and query commands build shorter payloads. Completions through `lpfc_cmpl_ct_disc_fdmi` retry specific local rejects, handle CT `FS_RJT` fallback from FDMI-2 or Smart SAN attributes to older masks, and sequence discovery registration: physical ports generally progress through `DHBA`, `DPRT`, `RHBA`, and `RPA`; vports use `DPRT` and `RPRT`, with `RPRT` deferred until the physical port `RHBA` completes.

VMID flow uses `lpfc_vmid_cmd` and `lpfc_cmpl_ct_cmd_vmid`. Register and deregister commands target `FDMI_DID` with application-server CT subtype, carry the local port ID, and encode one VMID object when needed. Completion of `RAPP_IDENT` records the returned app ID in the VMID hash-table entry and marks it registered. Completion of `DALLAPP_ID` clears active VMID slots, removes hash-table entries, and allows VMID again; selected rejects cause deregister-all to be retried later.

Delayed discovery is a small side path. `lpfc_delayed_disc_tmo` sets `WORKER_DELAYED_DISC_TMO` under `work_port_lock` and wakes the worker. `lpfc_delayed_disc_timeout_handler` clears `FC_DISC_DELAYED` and starts the SCR/name-server PLOGI sequence with `lpfc_do_scr_ns_plogi`.

## Dependencies

This file depends on Linux kernel allocation, locking, timer, PCI, block, UTS, and SCSI/Fibre Channel headers. It also depends heavily on local `lpfc` headers for SLI command formats, CT payload definitions, hardware constants, discovery state, vport/HBA structures, logging, debug tracing, NVMe/NVMET hooks, VMID definitions, and function prototypes.

Important local runtime dependencies include:

- SLI allocation/submission helpers: `lpfc_sli_get_iocbq`, `lpfc_sli_release_iocbq`, `lpfc_sli_issue_iocb`, `lpfc_sli_prep_gen_req`, `lpfc_sli_prep_xmit_seq64`, receive-buffer post/get helpers, and HBQ helpers.
- DMA allocation helpers: `lpfc_mbuf_alloc`, `lpfc_mbuf_free`, `lpfc_in_buf_free`, and `kmalloc_obj`.
- Discovery and node helpers: `lpfc_findnode_did`, `lpfc_setup_disc_node`, `lpfc_nlp_get`, `lpfc_nlp_put`, `lpfc_nlp_set_state`, `lpfc_disc_start`, `lpfc_disc_state_machine`, `lpfc_issue_els_prli`, `lpfc_issue_els_logo`, and RSCN handlers.
- Link and error helpers: `lpfc_els_chk_latt`, `lpfc_error_lost_link`, `lpfc_is_link_up`, and SLI status accessors such as `get_job_ulpstatus`, `get_job_word4`, and `get_job_data_placed`.
- BSG interfaces: `lpfc_bsg_ct_unsol_event` and `lpfc_bsg_ct_unsol_abort`.
- NVMe/NVMET interfaces: `lpfc_nvme_update_localport`, `lpfc_nvmet_update_targetport`, and NVMET recovery state transitions.
- VMID helpers and synchronization: VMID hash functions, VMID table state, `vmid_lock`, and kernel hash-table operations.

The file assumes CT payload structures and command constants are consistent with FC-GS name-server, FDMI, and application-server specifications as represented in the local headers.

## Integration Points

`lpfc_ct.o` is listed in `sources/linux/drivers/scsi/lpfc/Makefile` as part of `lpfc-objs`, so all APIs here are linked into the driver object. Prototypes for the exported functions are declared in `lpfc_crtn.h`, making the CT helpers callable from discovery, vport, init, SLI, VMID, and attribute-management code.

Name-server commands are initiated by discovery and vport flows. The search results show callers in discovery paths issuing `GID_FT`, `GID_PT`, registration commands, and `DA_ID`. Completion callbacks in this file feed back into discovery through node setup, RSCN flushing, `gidft_inp` and `num_disc_nodes` accounting, and `lpfc_disc_start`.

FDMI integration is triggered during discovery and by heartbeat/change-check logic. Physical-port FDMI registration gates vport `RPRT` registration through the `HBA_RHBA_CMPL` flag, while hostname and discovered-port-count changes cause targeted or full FDMI re-registration.

The SLI layer integrates the unsolicited CT path by assigning `lpfc_ct_unsol_event` as the CT unsolicited-event handler and calling `lpfc_ct_handle_unsol_abort` for aborted unsolicited CT sequences. This file then either rejects unsupported local management requests or hands BSG-visible CT traffic to the BSG path.

VMID integration uses FDMI fabric node lookup but the application-server CT subtype. It updates the vport VMID hash table and flags used by the broader VMID subsystem and fabric registration logic.

## Risks

DMA ownership is subtle. `lpfc_ct_cmd` transfers command, response, BPL, IOCB, and node-reference ownership to the completion path only after successful issue. Each failure label must release exactly the resources allocated so far. Changes around `lpfc_ct_free_iocb`, `lpfc_alloc_ct_rsp`, `lpfc_fdmi_cmd`, `lpfc_ns_cmd`, or `lpfc_vmid_cmd` can easily introduce leaks, double frees, or stale node references.

Endianness and payload sizing are high-risk. CT command fields, FDMI attribute lengths, BDE type/size words, DIDs, WWNs, and VMID app IDs mix CPU, big-endian wire, and little-endian BDE representations. Incorrect conversion or size rounding can produce malformed fabric requests that may only fail against specific switches.

Discovery state is race-sensitive. Completions check event tags, link-attention state, unloading flags, RSCN deferral, retry counters, and outstanding discovery counters. Missing one of these checks can process stale name-server responses after a link flip, leave discovery stuck, or start discovery too early.

FDMI fallback behavior is interoperability-sensitive. Switches may reject FDMI-2, Smart SAN, or vendor MI attributes. The completion path intentionally falls back to FDMI-1 masks or retries narrower masks; altering masks or sequencing can break registration on older fabrics.

Unsolicited CT handling depends on correct receive-buffer recycling. HBQ and non-HBQ paths differ in how BDE counts, sizes, and buffer lookup/free/repost operations work. Bugs here can deplete receive buffers or free the wrong DMA buffer under incoming fabric traffic.

VMID cleanup has locking and hash-table risk. `DALLAPP_ID` completion clears VMID slots and deletes hash nodes, while individual register/deregister commands update flags under `vmid_lock`. Changes must preserve lock discipline and avoid leaving hash entries pointing at zeroed slots.

Several paths intentionally treat failures as non-fatal. For example `DA_ID` clears CT flags even if the fabric request fails, and some FDMI failures simply stop retries. Tests should distinguish intentional best-effort behavior from accidental swallowed errors.

## Test and Build Signals

Build coverage should include compiling the `lpfc` driver with `CONFIG_SCSI_LPFC`, because `lpfc_ct.o` is part of `lpfc-objs`. Enabling `WARNINGS_BECOME_ERRORS` in the local Makefile path would make prototype, type, and conversion warnings more visible. GCOV flags are also present in the Makefile through `ccflags-$(GCOV)`, which can be useful for driver test builds that support coverage.

Useful static checks include sparse/endian analysis, because this file is dense with `cpu_to_be*`, `be*_to_cpu`, `cpu_to_le32`, `le32_to_cpu`, and wire-format structure writes. Resource-lifetime analysis should focus on all allocation failure labels and the transfer of ownership to completion callbacks.

Runtime validation needs fabric discovery scenarios rather than only compile tests. Important signals are successful name-server registration/query logs, correct discovery completion after `GID_FT`/`GID_PT`, correct retry behavior under local rejects, no stale processing after link events, and no receive-buffer starvation during unsolicited CT traffic.

FDMI validation should exercise physical-port and NPIV vport registration, FDMI-2 fallback to FDMI-1, Smart SAN/vendor MI optional attributes, hostname changes, and discovered-port-count changes. VMID validation should exercise register, deregister-one, deregister-all, reject/retry behavior, and hash-table state after completion.

No dedicated tests were run while preparing this report; the only build signal inspected was the local `lpfc` Makefile membership and direct prototypes in `lpfc_crtn.h`.
