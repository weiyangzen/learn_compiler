# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_sp.c

## Purpose

`qplib_sp.c` implements slow-path qplib operations for the bnxt_re RoCE driver. It sends firmware command-queue messages through RCFW to query device capabilities, configure function resource budgets, manage SGIDs and address handles, allocate/register/free memory-region and memory-window keys, query statistics, modify/query congestion-control parameters, read firmware contexts, and toggle RoCE mirror flow configuration. It is the command-construction and response-decoding counterpart to the public declarations in `qplib_sp.h`.

## Important APIs and Data Structures

- `bnxt_qplib_gid_zero` is the canonical all-zero GID used to identify and clear free SGID table entries.
- Device APIs: `bnxt_qplib_query_version()`, `bnxt_qplib_get_dev_attr()`, and `bnxt_qplib_set_func_resources()` populate `bnxt_qplib_dev_attr` and program firmware resource counts from `bnxt_qplib_ctx`.
- SGID APIs: `bnxt_qplib_get_sgid()`, `bnxt_qplib_add_sgid()`, and `bnxt_qplib_del_sgid()` inspect and mutate `bnxt_qplib_sgid_tbl`, optionally mirroring changes to firmware with ADD_GID/DELETE_GID commands.
- AH APIs: `bnxt_qplib_create_ah()` and `bnxt_qplib_destroy_ah()` translate `bnxt_qplib_ah` fields into firmware CREATE_AH/DESTROY_AH commands.
- MRW APIs: `bnxt_qplib_alloc_mrw()`, `bnxt_qplib_free_mrw()`, `bnxt_qplib_reg_mr()`, `bnxt_qplib_dereg_mrw()`, `bnxt_qplib_alloc_fast_reg_page_list()`, and `bnxt_qplib_free_fast_reg_page_list()` manage keys, PBL-backed MR registration, deregistration, and fast-register page lists.
- Statistics APIs: `bnxt_qplib_get_roce_stats()` fills `bnxt_qplib_roce_stats`; `bnxt_qplib_qext_stat()` fills `bnxt_qplib_ext_stat`.
- Congestion-control APIs: `bnxt_qplib_modify_cc()` and `bnxt_qplib_query_cc_param()` transfer base and P5/P7 extended CC fields using TLV encapsulation from `qplib_tlv.h`.
- Context/flow APIs: `bnxt_qplib_read_context()`, `bnxt_qplib_create_flow()`, and `bnxt_qplib_destroy_flow()`.

## Control Flow

Most functions follow the same slow-path pattern: prepare a firmware command with `bnxt_qplib_rcfw_cmd_prep()`, populate request fields with CPU-to-little-endian or CPU-to-big-endian conversions as required by the HSI layout, wrap the request/response/optional side buffer with `bnxt_qplib_fill_cmdqmsg()`, send through `bnxt_qplib_rcfw_send_message()`, then decode response or side-buffer fields on success.

`bnxt_qplib_get_dev_attr()` allocates a coherent side buffer for `creq_query_func_resp_sb`, issues QUERY_FUNC, and derives qplib limits from firmware. It adjusts limits for legacy chips, variable WQE mode, P7 CQ sizing, SGID doubling, max SRQ extension, max DPI support gated by HWRM interface version, PCIe atomic capability, and optional QP rate limiting. The side buffer is freed on all exits.

SGID addition scans for duplicates and the first zero entry, optionally sends ADD_GID with GID words, VLAN/priority tagging, source MAC, and stats context, then writes the software table and active count. SGID deletion scans by GID and VLAN, optionally sends DELETE_GID using the stored firmware hardware ID, then clears the entry, VLAN marker, active count, and hardware ID. Retrieval only checks the index and copies the stored GID.

MR registration first allocates or refreshes a PBL-backed `bnxt_qplib_hwq` when `num_pbls` is nonzero. It then builds REGISTER_MR using the HWQ PBL level and base DMA address when present, or level zero/system page size when no PBL is provided. Unified MR mode uses the PD ID as the submitted key and updates both lkey and rkey from the firmware XID on success. Failure frees newly allocated MR HWQ state.

Congestion-control modification starts with the legacy base command and, for P5/P7 chips, wraps the request in `struct bnxt_qplib_tlv_modify_cc_req`, prepares primary and secondary TLV headers, and fills gen1 extension fields. Querying uses a larger TLV side-buffer on P5/P7, reads the base fields in all cases, then decodes gen1 extension values and folds high inactivity-threshold bits back into the base parameter.

Statistics functions allocate DMA side buffers, issue query commands, and copy many firmware counters into qplib structs. `bnxt_qplib_get_roce_stats()` treats out-of-sequence drop count as a delta against `rcfw->oos_prev`, initializing the baseline on first use.

## Dependencies

The file includes Linux PCI/interrupt/spinlock/scheduler headers and local `roce_hsi.h`, `qplib_res.h`, `qplib_rcfw.h`, `qplib_sp.h`, and `qplib_tlv.h`. It depends heavily on firmware HSI request/response structures and constants such as `cmdq_*`, `creq_*`, opcode values, field masks, TLV types, and capability flags. It also uses coherent DMA allocation/free, PCIe capability reads, endian conversion helpers, kernel logging, and qplib resource helpers such as `bnxt_qplib_alloc_init_hwq()` and `bnxt_qplib_free_hwq()`.

## Integration Points

The primary integration boundary is RCFW command submission. Every external operation uses `struct bnxt_qplib_rcfw` from `res->rcfw` or a direct `rcfw` argument, so correctness depends on RCFW queue setup, response completion, and side-buffer DMA semantics. The file integrates with resource state through `struct bnxt_qplib_res`, `struct bnxt_qplib_ctx`, SGID tables, chip context feature checks, and device attributes. It also integrates with upper RDMA verbs flows through objects declared in `qplib_sp.h`: PDs, GIDs, AHs, MRWs, FRPLs, stats, and congestion-control parameters.

## Risks

- SGID table mutation has comments questioning whether an SGID lock is needed; concurrent add/delete/get callers could race active counts, free-slot detection, VLAN flags, or hardware IDs.
- `bnxt_qplib_add_sgid()` compares `&sgid_tbl->tbl[i]` with `gid` using `sizeof(*gid)`, which intentionally looks only at the leading GID bytes of `struct bnxt_qplib_gid_info`; this depends on field order staying unchanged.
- Firmware command fields mix little-endian and big-endian conversions, especially GID and MAC packing; incorrect conversion would create nonmatching GIDs or invalid address handles.
- Side-buffer allocation paths must keep `resp_size` aligned to `BNXT_QPLIB_CMDQE_UNITS`; bad sizing would corrupt response parsing.
- MR registration frees an existing `mr->hwq` before allocating a replacement for re-registration. A later failure leaves the MR without its previous hardware queue.
- TLV CC commands rely on `CHUNKS(sizeof(struct bnxt_qplib_tlv_modify_cc_req))` and embedded TLV layout matching firmware expectations.
- `bnxt_qplib_destroy_flow()` clears a zero-initialized `mirror_flags`, relying on the clear operation producing the firmware disable state.

## Test and Build Signals

Build signals are successful compilation of the bnxt_re slow-path object with all referenced HSI structures, opcodes, and qplib helper prototypes available. Focused runtime or integration signals include QUERY_VERSION/QUERY_FUNC success, correct device capability reporting across legacy/P5/P7 chips, SGID add/delete round trips, AH create/destroy with expected firmware IDs, MR allocate/register/deregister/free across normal and unified MR modes, stats side-buffer queries, P5/P7 TLV congestion-control modify/query, and clean DMA-free behavior on all error paths.
