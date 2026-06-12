# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_hsi.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_dd613389ab68_0001: lines 1-7575
- chunk_deb3231e8d57_0002: lines 7576-10880

## Synthesized Findings

### chunk_dd613389ab68_0001 lines 1-7575

# Chunk Research: chunk_dd613389ab68_0001

Source path: `sources/linux/drivers/net/ethernet/qlogic/qed/qed_hsi.h`  
Line range: 1-7575

## Scope

This chunk is the first 7,575 lines of `qed_hsi.h`, a hardware/software interface header for the QLogic/Marvell `qed` NIC driver. It defines wire-format and DMA-format structs, enum opcode spaces, packed bitfield masks, runtime-init offsets, and public initialization/configuration prototypes consumed by the driver and firmware command paths.

The chunk is declaration-heavy. It has no executable C function bodies, but it encodes control flow indirectly through ramrod command IDs, event opcodes, completion queue element opcodes, firmware context state fields, and helper API prototypes that are implemented elsewhere.

## APIs And Exported Contracts

- Header setup: guarded by `_QED_HSI_H`; includes Linux base types plus QED protocol HSI headers for common, storage, TCP, FCoE, Ethernet, iSCSI, NVMf/TCP, iWARP, RDMA, RoCE, and FCoE interface data. It forward-declares `struct qed_hwfn` and `struct qed_ptt` for register/runtime-init helper APIs.
- Common/core LL2 interface: defines common and core event/ramrod opcodes, LL2 error policy enums, LL2 RX/TX stats structs, RX producer updates, RX/TX BDs, RX CQE unions, queue start/stop/update ramrods, and core connection contexts across X/T/U/M/P/Y storms.
- Event ring interface: defines `union event_ring_data`, `struct event_ring_entry`, `struct event_ring_next_addr`, and `union event_ring_element`. The event payload depends on common, iSCSI, RDMA, VF-PF, cleanup, and firmware-error data.
- PF/VF slowpath control: defines PF start/update tunnel and DCB ramrods, VF start/stop ramrods, VF zone structs, personality and port-mode enums, tunnel classification modes, error/recovery scope enums, SPQE headers, and rate-limit update ramrods.
- DMAE/IGU/SDM/PXP/QM hardware descriptors: defines DMAE command layout and command-source/destination enums, DMAE parameter flags, IGU cleanup/command/mapping/MSI-X descriptors, parser encapsulation enable bits, QM bypass/opportunistic/PQ map structs, SDM aggregate interrupt command structs, and physical/virtual memory descriptors.
- Init-tool model: defines init requirement structs for BRB, ETS, NIG, QM port/PQ/RL/vport; init binary buffer headers; FW version/assert metadata; init mode/phase/split enums; init array headers; init operations and sources; IRO records; GTT BAR map constants; and a large generated table of runtime array offsets.
- Public helper prototypes in this chunk:
  - `qed_qm_pf_mem_size`
  - `qed_qm_common_rt_init`
  - `qed_qm_pf_rt_init`
  - `qed_init_pf_wfq`
  - `qed_init_pf_rl`
  - `qed_init_vport_wfq`
  - `qed_init_vport_tc_wfq`
  - `qed_init_global_rl`
  - `qed_send_qm_stop_cmd`
  - `qed_set_vxlan_dest_port`
  - `qed_set_vxlan_enable`
  - `qed_set_gre_enable`
  - `qed_set_geneve_dest_port`
  - `qed_set_geneve_enable`
  - `qed_set_vxlan_no_l2_enable`
  - `qed_gft_disable`
  - `qed_gft_config`
  - `qed_enable_context_validation`
  - `qed_get_protocol_type_str`
  - `qed_get_ramrod_cmd_id_str`
  - `qed_set_rdma_error_level`
  - `qed_fw_overlay_mem_alloc`
  - `qed_fw_overlay_init_ram`
  - `qed_fw_overlay_mem_free`
- Ethernet interface: defines Ethernet per-PF/per-queue stats, Ethernet storm connection contexts, Ethernet event and ramrod opcode spaces, filter command/header/type structs, RSS config, RX/TX vport modes, TPA params, RX/UDP/OpenFlow/GFT filter ramrods, RX/TX queue start/stop/update ramrods, vport start/stop/update ramrods, GFT CAM/profile/RAM structs, and E4/E5 Xstorm aggregate context variants.
- RDMA task and common RDMA interface: defines RDMA task contexts across Y/M/U/T storms, DIF-related task state, `rdma_task_context`, RDMA init/close/CNQ/CQ/MR/SRQ namespace ramrods, RDMA event and ramrod IDs, firmware return codes, TID type enum, SRQ/XRC contexts, and Ustorm RDMA connection aggregate context.
- TOE interface: defines TOE connection storm contexts, TOE init/offload/update ramrods, TOE RX/TX BDs and CQEs, TOE RSS/TSS/GRQ configuration, TOE ramrod IDs, RX and TX completion opcodes, TOE doorbell data, and TOE connection aggregate contexts.
- RoCE interface through the chunk boundary: defines RoCE X/T/U/M/P/Y storm contexts, `roce_conn_context`, CQE/error/event/DCQCN stats, create/modify/query/destroy QP ramrods, suspended-QP runtime/query layouts, UD QP ramrod, RoCE init/update function params, RoCE LL2 CQE payload, RoCE event and ramrod ID spaces, and begins `xstorm_roce_conn_ag_ctx_dq_ext_ld_part`.

## Control Flow Encoded By Data

- Ramrod command IDs model firmware slowpath operations. Common, core, Ethernet, TOE, RDMA, and RoCE each have separate command enums, and `struct ramrod_header`/`struct slow_path_element` provide the generic SPQE carrier with `cid`, `cmd_id`, `protocol_id`, `echo`, and DMA payload pointer.
- Event opcodes model asynchronous completions on the event ring. `struct event_ring_entry` carries `protocol_id`, `opcode`, `vf_id`, `echo`, `fw_return_code`, an async flag, and an 8-byte union payload. Callers must decode `data` according to the protocol/opcode pair.
- Queue lifecycle is represented by start/stop/update ramrods for LL2 core queues and Ethernet RX/TX queues. Queue start structs bind PBL addresses, CQE/BD rings, status block IDs/indexes, QM PQ IDs, MTU/vport IDs, completion flags, statistics IDs, TPH hints, PMD/notification flags, and producer/consumer addresses.
- PF/VF lifecycle control is represented by PF start/update, VF start/stop, initial cleanup, and VF zone structures. The PF start ramrod seeds event ring, consolidation queue, tunnel config, outer tag config, HSI version, personality, MF mode, and firmware error mode.
- Init-tool control is modeled as a small bytecode: `union init_op` discriminates reads, writes, raw ops, mode/phase conditionals, delays, and callbacks. Runtime offsets map symbolic register arrays into a generated runtime-init data buffer consumed by init logic implemented outside this header.
- QM control flow is exposed by helper prototypes and runtime structs: callers compute memory needs, initialize common engine runtime values, initialize PF runtime values, program PF/vport/global rate limit and WFQ, then optionally stop or release PQ ranges.
- Ethernet control flow includes filter add/remove/update, vport mode/RSS/TPA changes, GFT action/filter updates, and queue/vport start/stop/update operations. `eth_return_code` packs protocol return code and RX/TX origin in one byte.
- TOE control flow includes function init, offload initiation, terminate/query/update/reset/invalidate/searcher-delete ramrods, app buffer and page pointer rings, RX completion opcodes for TCP state/data events, TX completion opcodes, and doorbell updates.
- RDMA/RoCE control flow includes function init/close, CQ lifecycle, TID/MR registration and deregistration, SRQ create/modify/destroy, namespace tracking, QP create/modify/query/destroy/suspend/resume/flush operations, plus query/create suspended-QP runtime snapshots.

## State And Data Layout

- Endianness is explicit: hardware-visible fields generally use `__le16`, `__le32`, `struct regpair`, `dma_addr_t`, or fixed `u8` arrays. The layout is ABI-like: field order, size, padding, and reserved bits are significant for firmware compatibility.
- Bitfields are encoded as integer fields plus `*_MASK` and `*_SHIFT` macros. This pattern appears in nearly every aggregate context, BD, ramrod, mode/config struct, and completion/error struct. Callers are expected to use mask/shift helpers or equivalent operations rather than C bitfields.
- Storm contexts separate firmware state by processor/storm: Xstorm, Ystorm, Pstorm, Tstorm, Ustorm, and Mstorm. Aggregate contexts contain firmware condition flags (`CF*`), enable bits (`CF*EN`), rule enables, queue membership flags (`EXIST_IN_QM*`), flush/slow-path/terminate flags, producers/consumers, physical queue IDs, DPI values, and protocol-specific state such as EDPM, PSN, CQ producers, TCP sequence state, DIF state, and RoCE migration/flush state.
- Connection context structs compose per-storm state into one firmware context object:
  - `core_conn_context`
  - `eth_conn_context`
  - `toe_conn_context`
  - `roce_conn_context`
  - `rdma_task_context`
- Stats state uses `struct regpair` counters for 64-bit firmware-maintained quantities, including LL2, Ethernet tunnel/drop/TPA stats, RDMA sent/received stats, RoCE DCQCN and error/event counters, and per-port parser/drop stats.
- Runtime-init state is a generated symbolic index space. Offsets such as `CAU_REG_*_RT_OFFSET`, `PSWRQ2_REG_*_RT_OFFSET`, `QM_REG_*_RT_OFFSET`, `NIG_REG_*_RT_OFFSET`, and similar constants define positions in a runtime array rather than live variables in this header.
- DMA state is represented by host/firmware address pairs (`struct regpair`), PBL base addresses, page counts, buffer sizes, CQ/SQ/RQ/ORQ/IRQ PBLs, output-parameter DMA addresses, and `struct phys_mem_desc`/`struct virt_mem_desc` host allocation descriptors.

## Dependencies

- Linux infrastructure: `<linux/types.h>`, `<linux/io.h>`, `<linux/bitops.h>`, `<linux/delay.h>`, `<linux/kernel.h>`, `<linux/list.h>`, and `<linux/slab.h>` provide fixed-width types, endian types, `BIT()`, booleans, allocation and kernel helpers used by declarations/prototypes.
- QED shared HSI headers provide many referenced constants and structs: `struct regpair`, `parsing_and_err_flags`, `parsing_err_flags`, `igu_prod_cons_update`, `timers_context`, `tcp_init_params`, `tcp_offload_params`, `tcp_update_params`, `rdma_srq_id`, `tdif_task_context`, `rdif_task_context`, `union rdma_eqe_data`, iSCSI EQE/connect results, and protocol limits such as `NUM_OF_TCS`, `NUM_OF_GLOBAL_QUEUES`, `ETH_RSS_*`, `ETH_FILTER_RULES_COUNT`, `RDMA_MAX_IRQ_ELEMS_IN_PAGE`, and `MAX_NUM_PORTS`.
- The helper prototypes depend on implementation files outside this chunk, likely QED init/runtime and hardware access modules. They require valid `struct qed_hwfn`, `struct qed_ptt`, and register access semantics not defined in this header.
- Firmware compatibility is an external dependency. Many structs are firmware ABI contracts, not internal-only driver structs. Reserved fields and comments such as `$$KEEP_ENDIANNESS$$` imply generated HSI constraints that must match firmware images and init binaries.
- Runtime offset constants depend on generated init binaries and register definitions outside this file. Consumers must use matching firmware/init data; offset drift would silently program wrong runtime registers.

## Risks And Fragile Areas

- ABI/layout risk is high. Reordering fields, changing integer widths, converting explicit padding/reserved arrays, or replacing mask/shift fields with C bitfields can break firmware DMA interpretation.
- Endianness risk is high. Host-side code must populate `__le16`/`__le32` fields in little-endian form. Some structs are marked `$$KEEP_ENDIANNESS$$`, and raw byte arrays or MAC/GID arrays need careful byte-order handling.
- Bit mask duplication and generated names are error-prone. Several structs contain dense `flags0` through `flags14` fields with many similar `CF`, `CF_EN`, `RULE`, `FLUSH`, and `RESERVED` macros. A wrong mask or shift can manipulate a valid neighboring bit.
- Protocol/opcode spaces are separate but numerically overlapping. Code must use `protocol_id` with the correct per-protocol enum; interpreting a RoCE ramrod ID as Ethernet or common would be wrong despite similar carrier structs.
- Runtime offset arrays are fragile. Sizes such as CAU, PSWRQ2 ILT, QM, NIG, CDU, and PBF runtime ranges assume exact generated array layouts. Off-by-one use or firmware mismatch can corrupt unrelated initialization registers.
- Large DMA payload structs contain embedded arrays sized by external constants. Changes to `ETH_RSS_IND_TABLE_ENTRIES_NUM`, `NUM_OF_GLOBAL_QUEUES`, or `RDMA_MAX_IRQ_ELEMS_IN_PAGE` alter ABI payload size and must remain synchronized with firmware.
- Several comments contain typos or stale wording, for example "Retur" and "Enable or disable GRE tunnel" on a Geneve helper. The declarations are still meaningful, but generated comments should not be treated as authoritative when they conflict with field names.
- The chunk boundary cuts a struct mid-definition at line 7575. Any compile/layout conclusion for `struct xstorm_roce_conn_ag_ctx_dq_ext_ld_part` is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- `struct xstorm_roce_conn_ag_ctx_dq_ext_ld_part` begins at line 7398 and is incomplete at line 7575. Its remaining flags and trailing fields continue in the next chunk; any context-size or field-completeness analysis must be deferred.
- Later lines of `qed_hsi.h` likely define additional RoCE, iWARP, FCoE, iSCSI, NVMf/TCP, and storage protocol contexts and ramrods that integrate with enums and common carrier structs in this chunk.
- The include guard closes after this chunk, so the header's full dependency and declaration set cannot be validated from this chunk alone.
- Implementations for the public helper prototypes are not in this chunk. Cross-reference needed to verify return semantics, locking expectations, register access ordering, and error handling in actual callers/definitions.
- External HSI headers define many referenced data types and constants; their exact layouts are not visible in this chunk and must be reconciled in their own reports.


### chunk_deb3231e8d57_0002 lines 7576-10880

# Chunk Research: chunk_deb3231e8d57_0002

Source: `sources/linux/drivers/net/ethernet/qlogic/qed/qed_hsi.h` lines 7576-10880.

## Scope

This chunk is a firmware/driver hardware software interface section. It defines packed-looking C layouts, bit masks, shift constants, enums, and aggregate connection contexts for RDMA over Converged Ethernet (RoCE), iWARP, Fibre Channel over Ethernet (FCoE), and the beginning of iSCSI. There are no executable functions in this chunk; the "control flow" is encoded as firmware context state, condition flags (`CF*`), enable bits, rule enables, queue membership bits, flush/error/timer events, ramrod command IDs, and event/status enums.

The chunk starts in the tail of an earlier `E4XSTORMROCECONNAGCTXDQEXTLDPART` structure, then defines complete RoCE aggregate contexts, complete iWARP contexts and ramrod payloads, complete FCoE contexts and ramrod/event identifiers, and most/all iSCSI aggregate context layout visible before the file closes at line 10880.

## APIs And Data Contracts

### RoCE aggregate contexts

- Lines 7576-7623 complete a prior Xstorm RoCE DQ extension/loaded-part structure with `flags13`, `flags14`, queue/DPI words, generic registers, and `snd_nxt_psn`. This is cross-chunk state because the `struct` name and earlier fields are above line 7576.
- `struct mstorm_roce_conn_ag_ctx`, `mstorm_roce_req_conn_ag_ctx`, and `mstorm_roce_resp_conn_ag_ctx` are compact Mstorm RoCE aggregate contexts with `byte*`, `flags*`, `word*`, and `reg*` slots. Their APIs are the associated `*_MASK`/`*_SHIFT` macros for `BIT0`, `BIT1`, `CF0..CF2`, `CF*EN`, and `RULE0EN..RULE4EN`.
- `struct tstorm_roce_req_conn_ag_ctx` is request-side Tstorm RoCE state. Named state includes QM membership, receive/transmit CQE error bits, Mstorm flush, cached ORQ, timer/flush/force-completion/error-scan/SQ-drain condition flags and enables, DIF counters, PSN tracking (`snd_nxt_psn`, `snd_max_psn`), ORQ producer/cache fields, SQ consumer thresholds, DPI, and forced completion/DIF retransmit counters.
- `struct tstorm_roce_resp_conn_ag_ctx` is responder-side Tstorm RoCE state with QM membership, RX error notification to requester, Mstorm flush, TX/RX error CFs, flush CFs, RQ rule enable, PSN/rxmit echo, async error type, RQ producer/consumer, IRQ consumer, and DPI.
- `struct ustorm_roce_req_conn_ag_ctx` and `ustorm_roce_resp_conn_ag_ctx` are symmetric Ustorm request/response aggregate layouts exposing generic CFs, CF enables, rule enables, words, and registers.
- `struct xstorm_roce_req_conn_ag_ctx` is request-side Xstorm RoCE state. It exposes QM0/QM3 membership, MSDM/MSEM/Ystorm flush, error state, many CFs/enables including SQ flush, RX error, send retransmit, DIF error, SQ scan for completion, FMR/FME ended naming mismatch in macros, slow path, E2E credit, SQ producer, invalidate fence, ORQ fence, max ORD, migration, DPM port number, eDPM enable, physical queue, SQ producer/consumer/completion consumers, DIF error location, LSN/SSN, send PSNs, ORQ consumer threshold and consumer.
- `struct xstorm_roce_resp_conn_ag_ctx` mirrors responder-side Xstorm RoCE state with RX retransmit, RX error, force ACK, flush, IRQ producer rule, IRQ producer/consumer, rxmit opcode, rxmit PSN/id, rxmit byte length, PSN, and syndrome/MSN.
- `struct ystorm_roce_conn_ag_ctx`, `ystorm_roce_req_conn_ag_ctx`, and `ystorm_roce_resp_conn_ag_ctx` are small Ystorm generic aggregate layouts with CFs, rule enables, words, and registers.
- `enum roce_flavor` defines `PLAIN_ROCE`, routed RoCE IPv4/IPv6, and max sentinel.

### iWARP contexts and ramrods

- `ystorm_iwarp_conn_st_ctx`, `pstorm_iwarp_conn_st_ctx`, and `xstorm_iwarp_conn_st_ctx` are reserved static storm contexts of fixed `__le32` sizes.
- `struct xstorm_iwarp_conn_ag_ctx` is the largest iWARP aggregate context in this chunk. It defines QM0-QM3 membership, Ystorm flush/rewind send-max bit, timer stop, SQ flush, MPA/error wakeup trigger, DQ and queue flush CFs, slow path, send-terminate CF, rule enables for more-to-send, TX blocked, SQ-not-empty, SQ fence, IRQ-not-empty, HQ-not-full, ORQ read fence, ORQ-not-full, physical queues, SQ/IRQ/HQ/ORQ producers and consumers, sequence numbers, max ORD, packet/PDU size bytes, shared queue page address, and reserved registers.
- `struct tstorm_iwarp_conn_ag_ctx` defines Tstorm iWARP state for QM0, Mstorm flush or terminate-sent, cached ORQ, RQ post, MPA timeout, timer stop, TCP handshake complete/flush, error detection, SQ consumer rule, unaligned sequence, ORQ/HQ/RQ/IRQ fields, DPI, send sequence, and last HQ sequence.
- `tstorm_iwarp_conn_st_ctx`, `mstorm_iwarp_conn_st_ctx`, and `ustorm_iwarp_conn_st_ctx` are fixed reserved static contexts.
- `struct iwarp_conn_context` composes all iWARP storm static and aggregate contexts plus `timers_context`, `ustorm_rdma_conn_ag_ctx`, `regpair` padding, and Mstorm/Ustorm static contexts into the full per-connection context ABI.
- `struct iwarp_create_qp_ramrod_data` is the CreateQP request payload. It carries capability flags (FMR/reserved, signaled completions, RDMA read/write, atomic, SRQ, low-latency queue), PD, SQ/RQ page counts, CQ CIDs, SRQ ID, DPI, and physical queue IDs.
- `enum iwarp_eqe_async_opcode`, `enum iwarp_eqe_sync_opcode`, and `enum iwarp_fw_return_code` define event and completion/status namespaces for async connection/MPA/CQ/SRQ events, sync ramrod completions, and detailed TCP/MPA/QP/exception failure reasons.
- `iwarp_eqe_data_mpa_async_completion` and `iwarp_eqe_data_tcp_async_completion` are small EQE payloads with ULP data length and MPA/RTR mode metadata.
- `iwarp_init_func_params` and `iwarp_init_func_ramrod_data` define function-level iWARP initialization, combining RDMA init, TCP init, and an LL2 out-of-order queue index.
- `iwarp_modify_qp_new_state_type` and `iwarp_modify_qp_ramrod_data` define QP transition targets and modify-QP flags for RDMA op enables, state transition enable, physical queue update, and reserved bits.
- `mpa_rq_params`, `mpa_ulp_buffer`, `mpa_outgoing_params`, `iwarp_mpa_offload_ramrod_data`, and `iwarp_offload_params` define MPA/TCP offload buffers and negotiation parameters, including IRD/ORD, host buffer address/length, CRC/reject, TCP CID, connect side, RTR support bitfield, async EQE buffers, shared queue address, setup timeout, receive window, physical queues, stats counter, MPA mode, and source vport.
- `iwarp_query_qp_output_params`, `iwarp_query_qp_ramrod_data`, `iwarp_ramrod_cmd_id`, `iwarp_rxmit_stats_drv`, and `iwarp_tcp_offload_ramrod_data` define query output/error status, command IDs, retransmit stats counters, and combined TCP+iWARP offload payload.
- `mpa_negotiation_mode`, `mpa_rtr_type`, and `unaligned_opaque_data` define MPA mode constants, enhanced RTR combinations, and opaque LL2 unaligned packet metadata.
- `mstorm_iwarp_conn_ag_ctx`, `ustorm_iwarp_conn_ag_ctx`, and `ystorm_iwarp_conn_ag_ctx` define remaining iWARP storm aggregate contexts. Mstorm tracks invalidate-STag done and RCQ consumer thresholds. Ustorm tracks CQ arm/separate-event conditions and CQ producer/consumer state. Ystorm is generic CF/rule/register layout.

### FCoE contexts and ramrods

- `ystorm_fcoe_conn_st_ctx` defines Ystorm FCoE static connection state: function mode, class of service, configuration version, Ethernet/header sizing, stat RAM, MTU, FC payload limits, FCP command/response sizes, MSS, min frame size, protection information flags, protection-per-MSS bytes, PTU/log page sizing, VLAN flags, and transfer size.
- `fcoe_vlan_fields`, `fcoe_vlan_field_union`, `fcoe_vlan_vif_field_union`, and `pstorm_fcoe_eth_context_section` define VLAN/VIF encoding and Ethernet source/destination/VLAN metadata used by Pstorm FCoE.
- `pstorm_fcoe_conn_st_ctx` defines Pstorm static state including stat RAM, MSS, ABTS cleanup address, Ethernet context, source/destination FC IDs, VLAN/support flags, source MAC index, REC RR_TOV, and queue relative offset.
- `xstorm_fcoe_conn_st_ctx` defines Xstorm static state for work queues, transfer queue, response queue PBL/current/next page addresses, cached WQEs, MTU and FC payload sizing, PBL indexes, byte credits, protection info, page size, and queue/control flags.
- `xstorm_fcoe_conn_ag_ctx` defines Xstorm FCoE aggregate state. It includes QM0/QM3, DQ and flush/slow-path CFs, decision rule enables for XFERQ/SQ/RESPQ, physical queue, SQ/XFERQ/RESPQ producers and consumers, remaining I/O, and generic registers.
- `ustorm_fcoe_conn_st_ctx`, `tstorm_fcoe_conn_ag_ctx`, `ustorm_fcoe_conn_ag_ctx`, `tstorm_fcoe_conn_st_ctx`, `mstorm_fcoe_conn_ag_ctx`, `fcoe_mstorm_fcoe_conn_st_ctx_fp`, `fcoe_mstorm_fcoe_conn_st_ctx_non_fp`, and `mstorm_fcoe_conn_st_ctx` define the remaining FCoE per-storm contexts. Tstorm static state carries RX payload sizing, E_D_TOV, default queue, timers cleanup count, destination MAC, ramrod echo, mode, CQ/CMDQ offsets, and BDQ resource ID. Mstorm static state separates fast-path XFER/CQ/protection fields from non-fast-path connection/stat/PBL/queue counts.
- `fcoe_conn_context` composes all FCoE storm contexts with explicit padding and timer context into the full connection context ABI.
- `fcoe_conn_offload_ramrod_params`, `fcoe_conn_terminate_ramrod_params`, `fcoe_init_ramrod_params`, and `fcoe_stat_ramrod_params` wrap external FCoE ramrod data structures.
- `fcoe_event_type` and `fcoe_ramrod_cmd_id` define FCoE event and command ID namespaces.
- `ystorm_fcoe_conn_ag_ctx` is a generic Ystorm aggregate FCoE layout similar to other Ystorm aggregate contexts.

### iSCSI contexts

- `ystorm_iscsi_conn_st_ctx`, `pstorm_iscsi_tcp_conn_st_ctx`, and `xstorm_iscsi_tcp_conn_st_ctx` define reserved or combined TCP+iSCSI static contexts.
- `xstorm_iscsi_conn_ag_ctx` is a large Xstorm iSCSI aggregate context. It carries CDU validation, QM0/QM1/QM3 membership, timer-stop/update-state/DQ flush/Mstorm-Ustorm queue flush/proc-only-cleanup CFs, slow path, more-to-send decision, TX blocked, SQ/R2TQ/HQ decision rules, dummy-read/proc-only-cleanup state, physical queues, SQ/R2TQ/HQ producers and consumers, slow I/O counters, remain sequence, bytes to next PDU, HQ TCP sequence, expected StatSN, and fast retransmit sequence.
- `tstorm_iscsi_conn_ag_ctx`, `ustorm_iscsi_conn_ag_ctx`, `mstorm_iscsi_conn_ag_ctx`, `tstorm_iscsi_conn_st_ctx`, `mstorm_iscsi_tcp_conn_st_ctx`, and `ustorm_iscsi_conn_st_ctx` define Tstorm/Ustorm/Mstorm iSCSI aggregate and static contexts. Tstorm includes P2T/M2T flush, timer stop, OOO isle flush, checksum error count, and offload count. Ustorm/Mstorm are generic CF/rule/register contexts.
- `iscsi_conn_context` composes Y/P/X/T/U/M storm contexts, `pb_context` instances, `timers_context`, paddings, and combined static contexts into the full iSCSI connection context ABI.
- `iscsi_init_ramrod_params` combines external iSCSI SPE function init and TCP init data.
- `ystorm_iscsi_conn_ag_ctx` closes the file with a generic Ystorm iSCSI aggregate context.

## Control Flow Encoded In State

- Queue-manager membership bits such as `EXIST_IN_QM0`, `EXIST_IN_QM1`, `EXIST_IN_QM2`, and `EXIST_IN_QM3` indicate whether a firmware context is currently represented on specific hardware queues.
- CF fields are two-bit condition/state values; matching `*_EN` bits enable firmware evaluation or transition of those conditions. Named CFs show control edges: timers (`TIMER_CF`, `TIMER_STOP_ALL`, `DUMMY_TIMER_CF`), flush (`FLUSH_Q0`, `FLUSH_Q1`, `SQ_FLUSH`, `DQ_FLUSH`, Mstorm/MSEM/MSDM/Ystorm flushes), error (`RX_ERROR`, `TX_ERROR`, `DIF_ERROR`, `ERROR_STATE`, `ERROR_DETECTED`), retransmit (`SND_RXMIT`, `RXMIT`), CQ arm events, MPA timeout/wakeup, TCP handshake completion, and cleanup/proc-only cleanup.
- Rule-enable fields gate firmware scheduler decisions. Examples include SQ/CQ/IRQ/HQ/ORQ not-empty or not-full rules, SQ/XFERQ/RESPQ decisions, E2E credit, invalidate/ORQ fences, max ORD, CQ producer/consumer, and iSCSI R2TQ/HQ decisions.
- Ramrod command and event enums provide host-to-firmware request routing and firmware-to-host completion routing. The numeric iWARP sync/ramrod IDs start at 13, matching TCP offload command/event space rather than local zero-based numbering.
- Full connection context structs (`iwarp_conn_context`, `fcoe_conn_context`, `iscsi_conn_context`) define the memory order firmware expects when the driver allocates or initializes per-connection contexts.

## State And Dependencies

- All fields use kernel fixed-width aliases (`u8`, `__le16`, `__le32`) and helper structs (`regpair`, `timers_context`, `pb_context`) defined elsewhere in this header or included headers.
- iWARP depends on external RDMA/TCP definitions: `rdma_init_func_ramrod_data`, `tcp_init_params`, `ustorm_rdma_conn_ag_ctx`, `rdma_srq_id`, and `tcp_offload_params_opt2`.
- FCoE depends on externally defined FCoE payload types: `fcoe_wqe`, `fcoe_conn_offload_ramrod_data`, `fcoe_conn_terminate_ramrod_data`, `fcoe_init_func_ramrod_data`, and `fcoe_stat_ramrod_data`.
- iSCSI depends on external protocol/control structures: `iscsi_spe_func_init`, `tcp_init_params`, and `pb_context`.
- Context composition uses explicit `regpair` padding arrays to maintain ABI alignment and fixed offsets across firmware storms. The header does not show `__packed`, so ABI stability relies on field ordering, natural kernel type sizes, and compiler layout assumptions already established by surrounding HSI conventions.

## Risks

- These structures are firmware ABI contracts. Reordering fields, changing scalar types, deleting reserved slots, or altering padding would likely break hardware/FW interpretation even if C compilation succeeds.
- Bitfield macros are manually paired mask/shift constants. A stale or typoed name can silently manipulate the wrong bit. One visible example is `XSTORM_ROCE_REQ_CONN_AG_CTX_FMR_ENDED_CF_MASK` paired with `XSTORM_ROCE_REQ_CONN_AG_CTX_FME_ENDED_CF_EN_MASK`, which may be intentional historical naming or a typo requiring external confirmation.
- Many generic names (`reg*`, `word*`, `byte*`, `CF*`, `RULE*`) hide semantics. Driver code using these fields must rely on generated offsets or separate firmware documentation; local readability is low.
- Endianness is explicit for multi-byte firmware-visible values. Host code must use little-endian conversion helpers where it writes/reads these structures on non-little-endian systems.
- Several enum values are protocol-visible status or command numbers. Renumbering, inserting in the middle, or assuming zero-based contiguous local meaning can break compatibility with firmware completions.
- The chunk contains repeated structural patterns across protocols and storms. Mechanical changes risk copy/paste divergence between request/response or X/T/U/M/Y storm variants.

## Unresolved Cross-Chunk References

- The chunk begins inside a prior RoCE Xstorm DQ extension structure; the structure name and earlier fields are above line 7576.
- Definitions for common ABI helper types (`regpair`, `timers_context`, `pb_context`) are outside this chunk.
- Definitions for RDMA/TCP/FCoE/iSCSI ramrod payloads and protocol structs referenced here are outside this chunk: `rdma_init_func_ramrod_data`, `tcp_init_params`, `ustorm_rdma_conn_ag_ctx`, `rdma_srq_id`, `tcp_offload_params_opt2`, `fcoe_wqe`, `fcoe_conn_offload_ramrod_data`, `fcoe_conn_terminate_ramrod_data`, `fcoe_init_func_ramrod_data`, `fcoe_stat_ramrod_data`, and `iscsi_spe_func_init`.
- Actual driver code that initializes these contexts, sets the mask/shift bits, posts ramrods, and interprets EQEs is not in this chunk.
- Firmware semantics for numeric `CF*`, `RULE*`, reserved, and `A0_RESERVED*` slots are not resolved from this chunk alone.

