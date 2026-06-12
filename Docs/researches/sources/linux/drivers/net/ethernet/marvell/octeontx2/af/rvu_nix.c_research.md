# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_nix.c

## Purpose

`rvu_nix.c` is the Admin Function control-plane implementation for Marvell OcteonTX2/CN10K/CN20K NIX network interface blocks. It allocates and tears down NIX logical functions, programs hardware contexts through the NIX admin queue, owns transmit scheduler resource management, sets up receive and transmit link configuration, maintains multicast replication tables, and exposes many mailbox handlers used by PF/VF drivers. It is not a packet datapath file; it is the privileged orchestration layer that translates mailbox requests into RVU resource ownership, context memory allocation, NPC rules, CGX/RPM/LBK/SDP link setup, and NIX register writes.

## Important APIs and Data Structures

The file is centered on `struct rvu`, `struct rvu_hwinfo`, `struct rvu_block`, `struct rvu_pfvf`, and per-NIX `struct nix_hw` state. `get_nix_hw()`, `nix_get_nixlf()`, and `nix_get_struct_ptrs()` are the main lookup helpers that validate a PF/VF has an attached NIX LF and resolve its block-local state.

Hardware contexts are allocated into `qmem` areas stored on `struct rvu_pfvf`: `rq_ctx`, `sq_ctx`, `cq_ctx`, `rss_ctx`, `nix_qints_ctx`, and `cq_ints_ctx`, with `rq_bmap`, `sq_bmap`, and `cq_bmap` tracking enabled contexts. Admin queue requests use `struct nix_aq_enq_req` and chip-specific compatible forms such as `struct nix_cn10k_aq_enq_req`; response data is copied through `struct nix_aq_enq_rsp`.

Transmit scheduling is represented by `struct nix_txsch` arrays inside `struct nix_hw`, one per scheduler level from SMQ/MDQ through TL1. The `schq` bitmap stores allocation state, while `pfvf_map` records the owning PF/VF and flags such as `NIX_TXSCHQ_FREE` and `NIX_TXSCHQ_CFG_DONE`.

Multicast and mirror state uses `struct nix_mcast`, `struct nix_mce_list`, local `struct mce`, and `struct nix_mcast_grp`/`struct nix_mcast_grp_elem`. Ingress replication entries are programmed through NIX AQ MCE contexts; egress entries are programmed through `NIX_AF_TX_MCASTX()` registers.

Other important per-block state includes `nix_hw->bp` for backpressure IDs, `nix_hw->txvlan` for TX VTAG definition resources, `nix_hw->flowkey` for RSS flow-key algorithms, `nix_hw->lso` for segmentation formats, `nix_hw->mark_format` for packet color/mark formats, and `nix_hw->ipolicer` for CN10K ingress bandwidth profiles.

## Control Flow

Block initialization starts at `rvu_nix_init()`, which allocates `hw->nix`, walks every available NIX block with `rvu_get_next_nix_blkaddr()`, and calls `rvu_nix_block_init()`. Block init applies hardware workarounds, calibrates the X2P path, records DWRR capabilities, initializes the admin queue via `nix_aq_init()`, enables NDC behavior, configures CN10K-specific state, and then sets up shared block resources: TX scheduler bitmaps, policers, mark formats, multicast tables, TX VLAN resources, backpressure IDs, LSO formats, parser layer defaults, RSS flow-key algorithms, link credits, and RX channel backpressure.

LF allocation is handled by `rvu_mbox_handler_nix_lf_alloc()`. It validates queue counts, RSS sizes, and optional NPA/SSO PF_FUNC mappings, resets the LF, allocates queue and interrupt context memory, writes context-base and configuration CSRs, initializes RSS groups if requested, configures default VLAN TPIDs, LMTST, NPA/SSO and XQE settings, RX configuration, TX parse pkind, and then maps the LF to a CGX, LBK, SDP, or representor interface through `nix_interface_init()`. Interface init sets channel ranges, pkind, NPC unicast/promisc/broadcast entries, broadcast multicast replication membership, and default frame-size fields.

Admin queue operations flow through `rvu_mbox_handler_nix_aq_enq()` or `rvu_mbox_handler_nix_cn10k_aq_enq()` into `rvu_nix_aq_enq_inst()`. The block-specific worker `rvu_nix_blk_aq_enq_inst()` validates context type, queue index, LF ownership, multicast/bandwidth-profile exceptions, SQ-to-SMQ ownership, and then serializes AQ access with `aq->lock`. It places optional context and mask data at fixed offsets in AQ result memory, submits the instruction with `nix_aq_enqueue_wait()`, updates enabled-context bitmaps for RQ/SQ/CQ, and copies read contexts back into mailbox responses. `rvu_nix_aq_enq_inst()` adds a CQ write-verify retry loop for a documented hardware erratum.

TX scheduler requests are split across allocation, configuration, and free paths. `rvu_mbox_handler_nix_txsch_alloc()` validates capacity per level, handles fixed or free-form scheduler mapping, allocates queues under `rvu->rsrc_lock`, records PF/VF ownership, and resets link/shaper/schedule registers. `rvu_mbox_handler_nix_txschq_cfg()` validates register offsets and hierarchy relationships before writing scheduler CSRs, handles shaper enable/disable sequencing, injects the real NIX LF into SMQ config, blocks unsupported backpressure bits, and treats SMQ flush requests specially. Free paths flush SMQs, reset shaping/link config, clear XOFF, return queues to bitmaps, and sync NDC TX.

Receive-facing mailbox handlers manage MAC address programming, RX mode, frame size, RX checks, start/stop, and statistics. Start enables multicast membership, NPC defaults, MCAM flows, switch rules, representor notifications, and CGX IO; stop disables MCAM entries, multicast active state, CGX IO, switch rules, and representor state. LF teardown is broader than mailbox LF free: it disables and frees NPC entries, deinitializes interfaces, syncs RX twice, frees TX scheduler queues, disables active AQ contexts, resets PTP and flow-control configuration, frees context memory and bandwidth profiles, and flushes CPT context when inline IPsec SA base is active.

Multicast setup reserves per-PF broadcast, all-multicast, and promiscuous MCE lists at block init. Runtime multicast group APIs create/destroy/update group elements, allocate contiguous MCE list ranges, update hardware ingress or egress replication entries, update NPC MCAM actions with the new MCE start index, and clean groups or entries during FLR.

Policer flow starts with `nix_setup_ipolicers()` when hardware advertises support. It allocates per-layer bandwidth profile bitmaps and ownership arrays, initializes every hardware profile context through AQ, sets the policer time unit, and configures precolor parser definitions. Mailbox handlers allocate/free profiles and expose free counts. `rvu_nix_setup_ratelimit_aggr()` can aggregate leaf profiles by allocating or reusing a mid-layer profile keyed by an MCAM match id.

## Dependencies

This file depends on the RVU core helpers declared through `rvu.h`, hardware context structures in `rvu_struct.h`, register definitions in `rvu_reg.h`, NPC parser and MCAM helpers from `npc.h` and `rvu_npc_hash.h`, MCS state from `mcs.h`, and MAC/link helpers from `cgx.h` and `lmac_common.h`. It calls shared services such as `qmem_alloc()`, `qmem_free()`, `rvu_aq_alloc()`, `rvu_aq_free()`, `rvu_lf_reset()`, `rvu_read64()`, `rvu_write64()`, `rvu_poll_reg()`, `rvu_ndc_sync()`, and `rvu_ndc_fix_locked_cacheline()`.

It integrates heavily with NPC for pkind, default entries, flow entries, RSS action updates, MCAM action updates, unicast/allmulti/promisc/broadcast filters, and parse-mode reset. It also depends on CGX/RPM/LBK/SDP helpers for channel selection, FIFO length, IO start/stop, pause/PFC reset, TX enable, and link credit calculations. CPT helpers are used for inline IPsec and teardown-time context flushing.

## Integration Points

The public entry points are mostly mailbox handlers named `rvu_mbox_handler_nix_*`, plus exported support functions used by adjacent RVU modules: `rvu_nix_init()`, `rvu_nix_freemem()`, `rvu_nix_lf_teardown()`, `rvu_nix_flr_free_bpids()`, `rvu_nix_mcast_flr_free_entries()`, `rvu_nix_mcast_get_mce_index()`, `rvu_nix_mcast_update_mcam_entry()`, `rvu_nix_setup_ratelimit_aggr()`, `rvu_nix_tx_tl2_cfg()`, `rvu_nix_reset_mac()`, and `rvu_block_bcast_xon()`.

The file is the bridge between PF/VF mailbox protocol and hardware state. A PF/VF driver requests LF allocation, AQ context setup, scheduler queues, VLAN tag definitions, RSS flow keys, RX mode, MTU/FRS, policers, multicast groups, LSO formats, PTP TX, and inline IPsec configuration; this file validates ownership and hardware capabilities, then updates local bitmaps/maps and NIX/NPC/CGX/CPT state.

## Risks

Several paths rely on precise ownership maps and locks. Incorrect `pfvf_map`, context bitmap, BPID map, MCE list, or VLAN entry ownership can let one PF/VF affect another. TX scheduler hierarchy validation is especially important because shared aggregation levels permit PF/VF sharing only under constrained link/PF relationships.

Admin queue serialization is intentionally global per block because the hardware reuses the same result memory. Any future batching or lock bypass would need new result management. AQ errors are often collapsed to busy-style failures, and recovery calls into NDC cacheline unlock workarounds, so diagnosis can be hard.

The file contains silicon-specific conditionals and errata handling: CQ write retry, double RX sync, NIX clock/sticky-mode workarounds, shaper toggle waits, SMQ flush sequencing, DWRR MTU encoding differences, NDC dynamic caching behavior, CN20K NDC exclusion, MCS credit adjustment, and broadcast XON workaround. These paths are sensitive to register bit definitions and chip capability flags.

Multicast update code requires contiguous MCE allocation and careful rollback on failure. Some rollback paths attempt to restore previous list allocations and re-enable MCAM entries, so partial failures are a meaningful risk area. The ingress update logic also skips inactive entries by adjusting list starts, making off-by-one behavior important.

The policer aggregation code temporarily drops `rvu->rsrc_lock` inside `nix_clear_ratelimit_aggr()` to perform AQ reads and then reacquires it; callers must respect the documented lock context. Bandwidth profile validation depends on layer bits encoded into `qidx`, and misuse can cross leaf/mid/top ownership.

There are a few implementation details worth watching during maintenance: `rvu_nix_blk_aq_enq_inst()` uses `req->rq.ena` while updating SQ and CQ bitmaps in the WRITE path, which may be intentional layout reuse but reads suspiciously; `nix_link_config()` loops LBK RX link setup from `hw->cgx_links` while comparing to `hw->lbk_links`, which should be checked against expected link numbering; and several functions return Linux negative errors while mailbox handlers often return NIX-specific error codes.

## Test and Build Signals

Build coverage should include this driver with configurations for OcteonTX2, CN10K, and CN20K capability paths, plus both `CONFIG_NDC_DIS_DYNAMIC_CACHING` enabled and disabled. Compile warnings around structure casts between base, CN10K, and CN20K AQ request types would be high-signal because this file intentionally reuses compatible layouts.

Runtime signals include successful `rvu_nix_init()` across all implemented NIX blocks, AQ initialization without timeouts, LF allocation/free cycles for PFs, VFs, LBK VFs, SDP PF/VFs, and representors, repeated AQ INIT/WRITE/READ/LOCK operations for RQ/SQ/CQ/RSS/MCE/BANDPROF contexts, and FLR teardown without leaked scheduler queues, BPIDs, vtag entries, MCE groups, or bandwidth profiles.

Functional tests should exercise RSS flow-key allocation, TX scheduler allocation/configuration/free including SMQ flush, MTU/FRS updates across PF and VFs, promisc/allmulti mode with and without hardware multicast replication, multicast group create/update/destroy including rollback on allocation failure, VLAN tag allocation/free ownership checks, LSO custom format allocation, inline IPsec enable/disable, PTP TX toggles, and policer allocation/free plus rate-limit aggregation. Useful negative tests include invalid PF_FUNC mapping, invalid scheduler parent, out-of-range context index, unsupported shaping, non-contiguous multicast entry allocation, untrusted VF MAC/RX-mode changes, and NDC/AQ timeout handling.
