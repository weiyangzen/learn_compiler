# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_roce_hsi.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_97009aabede6_0001: lines 1-5907
- chunk_7fb706920b1c_0002: lines 5908-6450

## Synthesized Findings

### chunk_97009aabede6_0001 lines 1-5907

# Chunk Research: chunk_97009aabede6_0001

Source path: `sources/linux/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`
Line range: 1-5907

## Scope

This chunk is the opening and largest visible portion of the generated Broadcom NetXtreme-G RoCE hardware/software interface header. It starts the `_BNG_RE_HSI_H_` include guard, includes `<linux/bnge/hsi.h>`, and defines little-endian wire records, opcodes, flags, masks, shifts, and status values used by the BNG RoCE driver to communicate with firmware and hardware rings.

The range is data-only C ABI content. It contains no executable functions, but it defines the protocol layouts that later code casts onto DMA command queues, completion/event queues, send/receive work queues, and completion queues. The chunk ends mid-definition of `struct cq_res_raweth_qp1_v2`; the rest of that CQE layout and later notification/queue/table records are outside this range.

## APIs And Data Defined

- Include/API boundary:
  - Header guard `_BNG_RE_HSI_H_`.
  - Dependency on `<linux/bnge/hsi.h>` for common kernel/Broadcom HSI types and base definitions.
  - All structs use fixed-size C integer types and many `__le16`, `__le32`, and `__le64` members, making them host-visible representations of little-endian firmware/hardware records.
- Doorbell records:
  - `struct tx_doorbell`, `rx_doorbell`, `cmpl_doorbell`, and `status_doorbell` define 32-bit doorbell payloads with low index fields and high key values.
  - Completion doorbells also define `IDX_VALID` and `MASK` bits.
- Command queue and CREQ base records:
  - `struct cmdq_init` describes command queue PBL, queue level/size, CREQ ring id, and producer index.
  - `struct cmdq_base` defines the common command header fields `opcode`, `cmd_size`, `flags`, `cookie`, `resp_size`, and `resp_addr`.
  - `CMDQ_BASE_OPCODE_*` enumerates firmware commands from QP/SRQ/CQ/MR/GID management through firmware initialization, function query/resource setup, congestion-control, statistics, link aggregation, PNO/path features, mirror config, and RoCE config.
  - `struct creq_base` defines the common completion/event record shape with `type`, valid bit `v`, and `event`.
- Firmware and function commands:
  - `cmdq_query_version` / `creq_query_version_resp` expose firmware and HSI interface version fields.
  - `cmdq_initialize_fw` is the main bring-up ABI. It carries page-table levels and page sizes for QPC, MRW, SRQ, CQ, TQM, TIM, DBR, page-directory DMA addresses, resource counts, per-VF limits, statistics context, and driver version/build fields.
  - `cmdq_deinitialize_fw`, `cmdq_query_func`, `cmdq_set_func_resources`, `cmdq_read_context`, and `cmdq_map_tc_to_cos` define shutdown, capability discovery, resource sizing, context readback, and traffic-class-to-CoS programming.
  - `creq_query_func_resp_sb` is the major capability sideband block. It reports maximum resources, SGE/inline limits, TQM allocation requirements, capability flags for CC generations, optimized transmit, CQE v2, HW retransmission, link aggregation, fixed/variable WQEs, DCN, page-size support, CQ coalescing, memory-region read-only support, modify-QP rate limit support, destroy-context sideband support, mirror/ICRC features, PNO feature flags, EROCE DSCP defaults, max MPR/path/plane values, and rate-limit bounds.
- QP, SRQ, CQ, MR/MW, GID, QP1, and AH command families:
  - QP create/destroy/modify/query records define QP type values for RC, UD, raw ethertype, and GSI; SQ/RQ PBL configuration; queue sizes; SGE limits; CQ/SRQ/PD ids; IRRQ/ORRQ/MSN table pointers and sizes; extended stats context ids; scheduler queue ids; UDP source port and rate-limit modification fields; EROCE fields; and state transitions from reset through error.
  - Query-QP responses include both compact CREQ responses and sideband layouts. `query_qp_extend` adds function-id selection, multi-QP paging via `current_index`, and TLV response variants.
  - SRQ commands define PBL level/page size, event queue id, SRQ size/FWO/SGE, DPI, PD, steering tag, and query sideband data.
  - CQ commands define CQ PBL layout, CNQ id, size, FCO, DPI, steering tag, overflow/infinite/coalescing flags, resize parameters, and destroy response arm/event accounting.
  - MR/MW commands define MRW allocation kinds, register/deregister MR, PBL/log2 page sizes, access flags, keys, VA, sizes, read-only/EROCE flags, and bound-window reporting.
  - GID commands define add/delete/modify/query records carrying GID words, source MAC, VLAN/TPID fields, IPID, hardware and host GID indices, and optional stats context ids.
  - QP1 and AH commands define special GSI QP creation/destruction and address-handle destination GID, RoCE version, SGID index, flow label, VLAN, PD, destination MAC, traffic class, and CC enable.
- RoCE statistics and extended stats:
  - `struct roce_stats_ext_ctx` is a 240-byte DMA stats context with TX/RX RoCE packet, byte, ACK, CNP, ECN, retransmit, sequence, RNR, duplicate, and payload-cut counters.
  - Query stats commands support base stats, extended stats, allocated extended stats contexts, and v2 timestamped sideband results.
  - Sideband stats blocks are large arrays of `__le64` counters for errors, active QPs, overflows, packet/byte totals, and DCN/ECN/CNP behavior.
- Congestion-control and link aggregation:
  - Query and modify RoCE CC records define base CC parameters such as enable, TOS/DSCP/ECN, `g`, phase counts, initial current/target rates, VLAN PCP, RTT, CC mode, TCP CP, inactivity threshold, packets/time per phase, and transmit queue.
  - TLV variants add `cmd_discr`, `tlv_flags`, `tlv_type`, `length`, and `total_size` framing. Gen1, Gen2, Gen1-ext, and Gen2-ext TLVs define extensive masks and fields for CNP timing, rate-table parameters, randomization, DCN queue-level threshold/action tables, retransmission CC reset controls, and CR/BW conversion.
  - `cmdq_set_link_aggr_mode_cc` defines aggregation enable, active/member port maps, aggregation mode, and per-port stats contexts.
- RoCE mirror and global config:
  - `cmdq_roce_mirror_cfg` toggles mirror enable.
  - `cmdq_roce_cfg` configures feature bits such as ICRC check disable and force mirror enable, with response field `feat_cfg_cur`.
- Event records:
  - `creq_func_event` enumerates function-level firmware events and hardware block errors, including VF communication and resource exhaustion.
  - `creq_qp_event` provides generic QP-event status and event codes that mirror command opcodes plus asynchronous QP/CQ error notifications.
  - `creq_qp_error_notification` exposes requester and responder slow-path state reasons, QP xid, and SQ/RQ consumer indices.
  - `creq_cq_error_notification` exposes CQ error reasons such as invalid CQ, overflow, and load failures.
- Send queue and receive queue WQEs:
  - `sq_base` enumerates legacy and v3 WQE types for sends, RDMA read/write, atomics, local invalidate, fast-register PMR, bind, raw QP1 send, UD send, and UDP source-port change.
  - Common `sq_sge` is the 16-byte scatter/gather element of address/key/size.
  - PSN/MSN search records (`sq_psn_search`, `sq_psn_search_ext`, `sq_msn_search`, `sq_msn_search_v3`) describe retransmission lookup metadata.
  - Legacy full and header-only SQ WQEs are defined for send, raw QP1 send, RDMA, atomics, local invalidate, fast-register PMR, and bind.
  - v3 SQ WQEs compress many headers around `wqe_type`, common flags, `wqe_size`, `inline_length`, and `opaque`, then add operation-specific payloads for send, raw QP1 send, UD send, RDMA, atomics, local invalidate, fast-register PMR, bind, and UDP source-port change.
  - RQ WQEs define legacy 128-byte receive WQEs with `wr_id` and v3 512-byte receive WQEs with an opaque field and larger data area.
- CQEs:
  - `cq_base` defines common 32-byte CQE framing: three reserved 64-bit slots, `cqe_type_toggle`, `status`, and `opaque`.
  - Request CQEs report SQ consumer index and push/status bits.
  - Response CQEs for RC, UD, UD v2, UD CFA, UD CFA v2, raweth QP1, and the beginning of raweth QP1 v2 define received lengths, immediate or invalidation data, QP/MR handles, source MAC/QP data, SRQ/RQ work ids, RoCE IP version, metadata format, VLAN/CFA metadata, checksum/error parsing fields, and completion statuses.

## Control Flow

There is no C runtime control flow in this chunk. The control flow is an encoded firmware/hardware protocol:

1. Driver code initializes command and completion/event queues using `cmdq_init`, doorbell structures, and queue producer/consumer indices.
2. The driver posts a command record whose first bytes match `cmdq_base` or a command-specific extension. `opcode`, `cmd_size`, `cookie`, `resp_size`, and `resp_addr` drive firmware command dispatch and response placement.
3. Firmware writes a CREQ entry such as a command-specific `creq_*_resp`, a generic `creq_qp_event`, or a sideband-size response indicating that additional result data is available at the response DMA address.
4. For resource lifecycle operations, returned xids/context sizes from create commands become later inputs to modify/query/destroy commands and to WQE/CQE handling.
5. Data-path producer flow uses SQ/RQ WQE records. The driver fills a WQE variant, appends SGEs or inline data into the `data[]` area or following slots, updates producer indices, and rings the relevant doorbell.
6. Hardware writes CQEs whose `cqe_type_toggle` selects the concrete CQE layout and whose status/flags determine how the consumer translates firmware status into RDMA work-completion semantics.
7. Asynchronous hardware events arrive through CREQ records and use event/status/reason enums to route QP, CQ, function, and resource-exhaustion handling.

Important branch conditions are therefore external to this chunk but keyed by these fields: command `opcode`, CREQ `type`/`event`, CQE type masks, status enums, QP state masks, capability flags from `creq_query_func_resp_sb`, and TLV `MORE`/`REQUIRED` flags.

## State And Data Effects

- This header has no mutable state, but it defines the on-wire and in-DMA state that the driver and firmware share.
- Command state includes cookies, response DMA addresses, firmware resource ids, xids, page-table roots, queue sizes, PBL levels, PBL page sizes, steering tags, PD ids, CQ/SRQ/QP ids, and function/VF selectors.
- QP state is represented through create flags, QP types, modify masks, state transitions, access rights, PSNs, retry/RNR timers, MTU, MAC/GID/VLAN path fields, congestion-control enablement, external stats contexts, scheduler queues, UDP source ports, and rate limits.
- CQ and RQ/SQ state is represented through PBL descriptors, queue sizes, consumer indices, opaque work ids, SQ/RQ/SRQ work request ids, CQE toggle bits, and status fields.
- Memory-registration state is represented through MRW type, local/remote access flags, keys, virtual addresses, sizes, PBL pointers, page size logs, and bind/window metadata.
- Function/device capability state is captured by `creq_query_func_resp_sb`; other driver code uses these flags to enable or avoid features such as optimized modify QP, HW retransmission, CQ coalescing, v2 CQE parsing, extended stats contexts, PBL page-size controls, and rate limiting.
- Statistics state is exposed in DMA sideband buffers and stats contexts, not accumulated by this header.
- Reserved fields and bit masks are part of the ABI state contract: callers must zero or preserve fields as required by firmware even though the header itself does not enforce that.

## Dependencies

- Direct include dependency: `<linux/bnge/hsi.h>`.
- Kernel fixed-endian types such as `__le16`, `__le32`, and `__le64` must be available through Linux headers.
- Local BNG users visible in this repository include:
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_fw.c`, which includes this header and consumes CREQ event/capability definitions.
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_res.h` and `bng_res.c`, which include this header and use capability constants such as `CREQ_QUERY_FUNC_RESP_SB_MAX_SRQ_EXTENDED`.
  - `sources/linux/drivers/infiniband/hw/bng_re/bng_tlv.h`, which includes this header for TLV-shaped command/response layouts.
- Closely related `bnxt_re` code in the tree uses the same or related HSI names for verbs, queue sizing, WQE construction, CQE parsing, debugfs reporting, and command-response handling. That code is a useful semantic analogue, but this chunk belongs to the `bng_re` driver and should not be assumed to have identical runtime behavior.
- Firmware and hardware are implicit dependencies. Numeric opcodes, bit positions, sizes in comments, and structure layout/order must match the generated HSI source used by the device firmware.

## Risks And Invariants

- This file is explicitly generated. Manual edits to field order, struct size, masks, shifts, or numeric enum values risk breaking the firmware ABI while still compiling cleanly.
- Structure packing is implicit through field choices and ordering. Adding padding, changing field types, or compiling under incompatible layout assumptions would corrupt command, WQE, CQE, or sideband interpretation.
- All multi-byte values are little-endian. Consumers must convert appropriately and must not treat `__le*` fields as host-endian integers.
- Masks and shifts must be applied consistently. Many fields share a storage word, such as page size plus level, VLAN id plus TPID/enables, state plus notification bits, QP function ids, CQE type plus toggle, and metadata plus high source-QP bits.
- Common command and CREQ header fields are duplicated in each command-specific struct. Any divergence between the base layout and specific structs would make generic posting or response code unsafe.
- Capability gates matter. Features such as v3 WQEs, CQE v2 metadata, optimized transmit, HW retransmission, extended stats contexts, CQ coalescing, rate limiting, mirror config, and RoCE config should be used only after the associated capability fields say they are supported.
- Some enums have gaps or non-obvious spellings inherited from generated input, for example `SEND_W_IMMEAD`, raweth QP1 parser values, and sparse event opcodes. Cleanup or renaming would break existing token references.
- Query/modify TLVs have `MORE` and `REQUIRED` flags and per-TLV `length`/`total_size` fields. Incorrect chaining or length handling can make firmware reject CC configuration or misparse later TLVs.
- The chunk contains both legacy and v3 WQE/CQE layouts. Consumers must choose the correct layout for the negotiated device generation and queue mode; interpreting a v3 CQE as legacy or vice versa will corrupt completions.
- CQE status enums differ by CQE type. A shared numeric status translation must account for the specific CQE record being parsed.
- The chunk ends inside `struct cq_res_raweth_qp1_v2`; any syntactic, size, or parser validation limited to this chunk will see an incomplete struct by design.

## Unresolved Cross-Chunk References

- Lines after 5907 contain the remainder of `struct cq_res_raweth_qp1_v2`, subsequent CQE/event/queue/table definitions, and the closing `#endif`. This chunk cannot validate the final size or all fields of that raweth QP1 v2 CQE.
- The BNG runtime code that posts commands, fills WQEs, parses CQEs, and handles CREQ events is outside this chunk. In this repository the main visible local references are in `bng_fw.c`, `bng_res.*`, and `bng_tlv.h`.
- The generator and authoritative firmware HSI specification are not present in this chunk, so the rationale for reserved fields, opcode gaps, and exact generated names remains external.
- The meaning of some imported base definitions from `<linux/bnge/hsi.h>` is outside this file.
- Later chunks may define notification queues, PTU tables, or additional completion structures that interact with the command/resource ids and CQE formats introduced here.


### chunk_7fb706920b1c_0002 lines 5908-6450

# Chunk Research: chunk_7fb706920b1c_0002

Source: `sources/linux/drivers/infiniband/hw/bng_re/bng_roce_hsi.h`
Line range: 5908-6450

## Scope

This chunk is the tail of the Broadcom NetXtreme RoCE hardware/software interface header. It defines packed wire-format entries and bitfield constants for completion queue entries, notification queue entries, read/atomic request tracking records, and PTU page-table entries. It contains no executable functions; the API surface is the set of C structs and `#define` masks consumed by the rest of the driver when programming or decoding DMA-backed hardware rings.

The range begins in the middle of `struct cq_res_raweth_qp1_v2` and ends with the header guard close. The opening fields and some mask definitions for the v2 raw Ethernet QP1 CQE live in the preceding chunk.

## APIs And Data Layouts

### Raw Ethernet QP1 v2 CQE tail

Lines 5908-5958 finish `struct cq_res_raweth_qp1_v2`:

- `raweth_qp1_flags2` metadata format values include action record pointer, tunnel ID, CHDR data, and header offset. `META_FORMAT_LAST` is `HDR_OFFSET`, so v2 does not advertise the v3 `VNIC_ID` format found later in this chunk.
- `IP_TYPE`, `COMPLETE_CHECKSUM_CALC`, `CS_OK_MASK`, and `COMPLETE_CHECKSUM_MASK` define checksum and IP-family/status extraction from `raweth_qp1_flags2`.
- `cfa_metadata2` is a raw 32-bit metadata payload.
- `cqe_type_toggle` carries the CQE ownership toggle and CQE type selector. Type value is `RES_RAWETH_QP1` at `(0x3 << 1)`.
- `status` enumerates v2 raw Ethernet receive completion errors: local access, hardware local length, local protection, local QP operation, memory management operation, work-request flushed, and hardware flush.
- `flags` currently exposes SRQ-vs-RQ source selection.
- `raweth_qp1_payload_offset_srq_or_rq_wr_id` combines a 20-bit SRQ/RQ WR ID, 4 bits of CFA metadata1 including TPID selection/validity, and an 8-bit payload offset.

### Generic CQE control entries

`struct cq_terminal` at lines 5960-5978 is a 32-byte terminal CQE containing `qp_handle`, send and receive consumer indices, a CQE type/toggle byte, a status byte, and reserved fields. Its only status value is OK. The CQE type value is terminal `(0xe << 1)`.

`struct cq_cutoff` at lines 5980-5998 is a 32-byte cut-off CQE with three reserved 64-bit words, `cqe_type_toggle`, status, and reserved trailer fields. Besides the common toggle and CQE type bits, it defines `RESIZE_TOGGLE_MASK` over bits 5-6. This suggests consumers must preserve/extract resize state separately from the normal CQE ownership toggle.

### CQE v3 request and receive formats

`struct cq_req_v3` at lines 6000-6031 describes v3 send/request completions:

- Carries `qp_handle`, `sq_cons_idx`, and an `opaque` value returned from the work request.
- `cqe_type_toggle` has the standard toggle, type mask/shift, v3 request type value `(0x8 << 1)`, and a `PUSH` bit at `0x20`.
- `status` maps transport and local error conditions including bad response, local length/QP/protection/memory-management errors, remote invalid request/access/operation errors, RNR retry exhaustion, transport retry exhaustion, flushed WR, and CQ overflow.

`struct cq_res_rc_v3` at lines 6033-6068 describes v3 reliable-connected receive completions:

- Payload fields include `length`, `imm_data_or_inv_r_key`, `qp_handle`, `mr_handle`, and `opaque`.
- `flags` encode SRQ source, immediate data presence, invalidate-key presence, and whether the operation is SEND or RDMA WRITE.
- `status` includes OK, local length/QP/protection/access errors, remote invalid request, flushed WR, hardware flush, and overflow.

`struct cq_res_ud_v3` at lines 6070-6111 describes v3 unreliable datagram receive completions:

- `length` is 14 bits, followed by `src_qp_high`, `imm_data`, `qp_handle`, `src_mac[3]`, `src_qp_low`, and `opaque`.
- `src_qp_high` plus `src_qp_low` form the remote source QP number, while the three `__le16` MAC words encode the source MAC as hardware presents it.
- `flags` encode SRQ source, immediate data, unused bits, and RoCE IP version values: v1, v2 IPv4, and v2 IPv6.
- Error status coverage is narrower than `cq_req_v3`, focused on local receive errors, flushed/hardware flush, and overflow.

`struct cq_res_raweth_qp1_v3` at lines 6113-6218 is a v3 raw Ethernet QP1 receive CQE. It is more metadata-heavy than the UD/RC formats:

- `length` is 14 bits.
- `raweth_qp1_flags_cfa_metadata1` combines a packet `ERROR` bit, inner type (`ITYPE`) values for IP/TCP/UDP/FCoE/RoCE/ICMP/PTP, and CFA metadata1 TPID/valid bits.
- `raweth_qp1_errors` separates checksum bits, tunnel packet parse errors, and outer packet parse errors. Outer packet errors include bad L3 version/header length/TTL, total-length errors, UDP total error, L4 header/option length issues, and L4 SUPAR CRC.
- `cfa_metadata0` exposes VLAN ID, DE, and priority.
- `raweth_qp1_flags2` contains IP/L4 checksum calculated bits for outer and tunnel headers, metadata format values, IP type, complete checksum calculation, tunnel IP type, and full 16-bit complete checksum.
- `cfa_metadata2` is another 32-bit metadata payload.
- `cqe_type_toggle` uses v3 raw Ethernet type `(0xb << 1)`.
- `status` is receive-oriented: OK, hardware local length, local QP/protection, flushed, hardware flush, and overflow.
- `flags` only exposes SRQ source; `raweth_qp1_payload_offset` is a separate byte in v3, unlike the combined v2 tail field.
- `opaque` closes the 32-byte entry.

`struct cq_res_ud_cfa_v3` at lines 6220-6286 is a v3 UD receive completion variant with CFA metadata:

- Starts with `length`, `cfa_metadata0`, `imm_data`, and a combined `qid_cfa_metadata1_src_qp_high` word.
- The combined word encodes QID, unused bits, CFA metadata1 TPID/valid bits, and source QP high byte.
- It carries `cfa_metadata2`, `src_mac[3]`, `src_qp_low`, `cqe_type_toggle`, status, flags, and `opaque`.
- `flags` combine SRQ source, immediate-data presence, RoCE IP version, and metadata format. Metadata formats mirror raw Ethernet v3 and include `VNIC_ID`.

### Notification queue entries

`struct nq_base` at lines 6288-6308 is the generic 16-byte NQ entry view:

- `info10_type` has a 6-bit type and a 10-bit info field.
- Supported type constants are CQ notification, SRQ event, DBQ event, QP event, function event, and NQ reassign.
- `info63_v[2]` provides a 64-bit-ish payload where bit 0 is valid and the rest is info payload.

Specialized NQ entry layouts follow:

- `struct nq_cn` at lines 6310-6324 represents CQ notifications. It includes type/toggle bits, `cq_handle_low`, valid bit, and `cq_handle_high`.
- `struct nq_srq_event` at lines 6326-6343 represents SRQ threshold events. It includes type/toggle, event code, SRQ handle low/high, and valid bit.
- `struct nq_dbq_event` at lines 6345-6368 represents doorbell queue threshold events. It includes DB PFID, DB DPI, valid bit, and a combined DB type/DB XID field.
- `struct nq_reassign` at lines 6370-6382 represents NQ reassignment notifications. It carries CQ handle low/high and valid bit.

The base view includes QP and function event type values, but this chunk only defines specialized layouts for CQ notification, SRQ event, DBQ event, and reassign. QP/function event layouts must be defined elsewhere or handled through a generic view.

### XRRQ request tracking entries

`struct xrrq_irrq` at lines 6384-6404 is a 32-byte inbound read/atomic request record:

- `credits_type` packs request type bit and credits field.
- Type values distinguish read request from atomic request.
- `psn` and `msn` are 24-bit fields.
- `va_or_atomic_result`, `rdma_r_key`, and `length` provide the memory/atomic payload context.

`struct xrrq_orrq` at lines 6406-6426 is the outbound counterpart:

- `num_sges_type` packs request type and SGE count.
- `length`, `psn`, and `end_psn` describe the outstanding request range.
- `first_sge_phy_or_sing_sge_va`, `single_sge_l_key`, and `single_sge_size` describe the first or single SGE.

These layouts are ABI declarations only in this chunk; no local code in the visible `bng_re` tree directly references the struct names.

### PTU page table entries

`struct ptu_pte` at lines 6428-6438 is a 64-bit page table entry stored as two `__le32` words. It defines:

- `VALID` bit 0.
- `LAST` bit 1.
- `NEXT_TO_LAST` bit 2.
- Unused low bits 3-11.
- Page address bits 12-63 through `PAGE_MASK`.

`struct ptu_pde` at lines 6440-6448 is a 64-bit page directory entry stored as two `__le32` words. It defines:

- `VALID` bit 0.
- Unused low bits 1-11.
- Page address bits 12-63 through `PAGE_MASK`.

`bng_res.c` uses `PTU_PTE_VALID`, `PTU_PTE_LAST`, and `PTU_PTE_NEXT_TO_LAST` when filling PBL/PDL pages for hardware queues. I did not find direct references to `struct ptu_pte`, `struct ptu_pde`, `PTU_PTE_PAGE_MASK`, or the PDE macros in the visible driver subset.

## Control Flow

There is no direct control flow in this range. Runtime behavior comes from external ring producers/consumers interpreting these fields:

- CQ polling code is expected to read `cqe_type_toggle`, validate ownership via the toggle bit, classify the CQE using `*_CQE_TYPE_MASK` and `*_CQE_TYPE_*` values, then decode the matching struct and status/flags.
- CQ terminal and cut-off entries are control completions rather than normal work completions. Terminal entries expose SQ/RQ consumer indices; cut-off entries expose resize toggles.
- NQ handling is expected to view entries through `nq_base` or a type-specific struct, test the valid bit, dispatch on the 6-bit type, and reconstruct handle values from low/high words where needed.
- PBL construction in `bng_res.c` sets PTU PTE valid bits for page pointers and marks last/next-to-last queue pages, creating the state that firmware/hardware later walks through the PTU layout.

## State And Invariants

- CQE structs in this chunk are documented as `size:256b/32B`; NQ structs are `size:128b/16B`; PTU entries are `size:64b/8B`. Any compiler packing, alignment, or field type change would break the hardware ABI.
- Multi-byte fields use little-endian kernel types (`__le16`, `__le32`, `__le64`). Consumers must use endian conversion before arithmetic or bit extraction on non-native-endian systems.
- CQE ownership and classification are colocated in `cqe_type_toggle`. Bit 0 is the toggle, bits 1-4 are type, and some entries use higher bits for entry-specific state such as push or resize toggle.
- Several fields are packed composites rather than independent values: raw Ethernet v2 `raweth_qp1_payload_offset_srq_or_rq_wr_id`, UD-CFA v3 `qid_cfa_metadata1_src_qp_high`, NQ DBQ `db_type_db_xid`, PTU 64-bit page words, and the XRRQ type/count/credit fields.
- `*_LAST` constants act as enum sentinels but are not counts. Code must compare against exact encoded values, not iterate from zero and assume all intervening values are valid.
- PTU page addresses assume 4 KiB alignment because page address masks start at bit 12. The low bits are consumed by validity and queue-end markers.

## Dependencies

- Depends on Linux fixed-width/endian types (`u8`, `__le16`, `__le32`, `__le64`) from surrounding kernel headers included before or by this header.
- The header is consumed by the `bng_re` driver as the RoCE HSI ABI definition. `bng_res.c` directly uses `PTU_PTE_VALID`, `PTU_PTE_LAST`, and `PTU_PTE_NEXT_TO_LAST` to build queue page lists.
- `bng_res.h` rings NQ doorbells using `DBC_DBC_TYPE_NQ` and `DBC_DBC_TYPE_NQ_ARM`, tying notification queue entries from this chunk to the doorbell path, though those DBC constants are defined outside this line range.
- `bng_dev.c` allocates an NQ ring for the CREQ path via `RING_ALLOC_REQ_RING_TYPE_NQ`, MSI-X ring IDs, and doorbell offsets. The actual NQ entry decoding is not present in this chunk.
- CQE/NQE type values in this chunk must align with firmware-generated entries and with any poll/dispatch logic elsewhere in the driver.

## Risks And Edge Cases

- The line range starts mid-struct. A merged report must reconnect lines 5908-5958 to the earlier `cq_res_raweth_qp1_v2` fields; otherwise the v2 raw Ethernet layout appears incomplete.
- V2 and v3 raw Ethernet CQEs have similar names but different packing. V2 combines payload offset and WR ID in a 32-bit field, while v3 uses separate `raweth_qp1_payload_offset` and `opaque` fields. Reusing v2 extraction against v3 entries would corrupt completions.
- Status numeric values are not uniform across CQE types. For example, v2 raw Ethernet uses `WORK_REQUEST_FLUSHED_ERR` at `0x7`, while v3 receive formats use `0xd`; generic status translation must branch by CQE type/version.
- `CQ_CUTOFF_RESIZE_TOGGLE_MASK` overlaps the upper bits of `cqe_type_toggle`; code that only masks toggle/type may accidentally drop resize state or misclassify entries if it assumes higher bits are always zero.
- `src_mac[3]` as `__le16` words is ABI-driven and not naturally byte-addressed. Formatting it as a normal MAC address requires careful endian/order handling.
- PTU entries are represented as two `__le32` words but page masks are 64-bit. Writers in `bng_res.c` appear to store `dma_addr_t` values through `dma_addr_t **`; any mismatch between entry width, host pointer width, DMA address width, and endian expectations is a high-risk ABI area.
- `PTU_PTE_LAST` and `PTU_PTE_NEXT_TO_LAST` are only set for `BNG_HWQ_TYPE_QUEUE` in the visible allocation path. Any other ring type needing those markers would depend on external setup not visible in this chunk.
- Many reserved and unused bits are explicitly masked. Producers should zero them and consumers should mask them out; treating a full field as a plain enum risks future hardware-extension incompatibility.

## Unresolved Cross-Chunk References

- The beginning of `struct cq_res_raweth_qp1_v2`, including its opening comment and early fields, is before line 5908.
- Earlier CQE versions and common CQE base/type definitions likely appear before this range and are needed to map all completion formats in one dispatcher.
- NQ QP event and function event type values are listed in `nq_base`, but specialized layouts for those event types are not visible in this chunk.
- The code that polls CQ/NQ rings and translates status values into InfiniBand work completion statuses is outside this chunk or absent from the visible direct references.
- The constants `DBC_DBC_TYPE_NQ`, `DBC_DBC_TYPE_NQ_ARM`, `RING_ALLOC_REQ_RING_TYPE_NQ`, and queue-level macros used with PTU entries are defined outside this range.
- The hardware/firmware contract that explains CFA metadata formats, CHDR data, VNIC ID, QID, and tunnel checksum semantics is not included in this header slice.

