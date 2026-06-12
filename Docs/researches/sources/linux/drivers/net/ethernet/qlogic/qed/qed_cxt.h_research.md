# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_cxt.h

## Purpose

`qed_cxt.h` declares the QED context-manager interface and the core internal structures shared by context setup, ILT allocation, CID management, and task/SRQ memory lookup. It is the contract between the context implementation and other QED driver components that need to size resources, initialize hardware, acquire/release CIDs, or inspect context memory.

## Important APIs/data structures

- `struct qed_cxt_info` is the input/output descriptor for `qed_cxt_get_cid_info()`: caller supplies `iid`, and the function fills `p_cxt` and protocol `type`.
- `struct qed_tid_mem` describes force-load TID memory blocks, including `tid_size`, `num_tids_per_block`, page waste, and up to `MAX_TID_BLOCKS` block pointers.
- `enum qed_cxt_elem_type` identifies dynamic ILT element classes: connection context, SRQ, task, and XRC SRQ.
- `struct qed_tid_seg` stores per-task-segment count, task type, and whether force-load memory exists.
- `struct qed_conn_type_cfg` collects CID and TID resources for one protocol type.
- `struct qed_ilt_cli_blk` and `struct qed_ilt_client_cfg` represent computed ILT block/client layout, boundaries, page size registers, PF/VF blocks, and dynamic-line metadata.
- `struct qed_cid_acquired_map` tracks CID ranges and bitmap state.
- `struct qed_src_t2` tracks Searcher T2 DMA pages and free-list endpoints.
- `struct qed_cxt_mngr` is the central state object attached to `struct qed_hwfn`.

The header declares lifecycle, sizing, runtime-init, CID, dynamic ILT, task-context, and CDUT page-count functions implemented by `qed_cxt.c`.

## Control flow

Consumers allocate the manager with `qed_cxt_mngr_alloc()`, populate resource counts through `qed_cxt_set_pf_params()`, compute ILT layout with `qed_cxt_cfg_ilt_compute()`, allocate backing tables with `qed_cxt_tables_alloc()`, and initialize hardware through `qed_cxt_hw_init_common()` and `qed_cxt_hw_init_pf()`. After setup, callers acquire/release CIDs through the public wrappers, access contexts through lookup helpers, and use dynamic ILT routines for RDMA-oriented lazy allocation.

## Dependencies

The header includes kernel type/slab definitions, `linux/qed/qed_if.h`, `qed_hsi.h`, and `qed.h`. Its types rely on QED protocol enums, PCI personalities, HSI context structures, ILT client IDs, `struct qed_hwfn`, `struct qed_ptt`, `struct qed_qm_iids`, `struct phys_mem_desc`, and constants such as `MAX_ILT_CLIENTS`, `MAX_NUM_VFS`, and protocol IDs.

## Integration points

This header is included by the context implementation and by other QED modules that need context services. Notable exported integration points include QM initialization/reconfiguration (`qed_qm_init_pf()`, `qed_qm_reconf()`), RDMA dynamic ILT (`qed_cxt_dynamic_ilt_alloc()` and `qed_cxt_free_proto_ilt()`), storage TID memory access (`qed_cxt_get_tid_mem_info()`, `qed_cxt_get_task_ctx()`), and PF update/hardware setup paths that depend on computed CDUT page counts.

## Risks

- The header exposes internal layout structures, so misuse by other files can couple callers to implementation details.
- `MAX_TID_BLOCKS` bounds the number of returned TID memory blocks; ILT sizing changes must stay below this expectation.
- `QED_CXT_PF_CID` uses `0xff` as a sentinel distinct from VF indices; all callers must preserve that convention.
- The task segment constants assume four PF task segments and one VF task segment; changing hardware protocol layout would require broad updates.
- Function prototypes expose dynamic ILT as generic by element type, but comments in the implementation indicate RoCE-specific assumptions.

## Test/build signals

Successful builds should cover all files including this header under the same QED configuration combinations as `qed_cxt.c`, especially RDMA and storage personalities. Compile-time signals include consistent definitions of HSI protocol IDs, ILT client IDs, and structure sizes. Runtime signals include successful manager allocation, ILT computation, CID acquire/release, task context lookup, and QM reconfiguration through the declared APIs.
