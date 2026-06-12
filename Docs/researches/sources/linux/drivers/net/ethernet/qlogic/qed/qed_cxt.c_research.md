# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_cxt.c

## Purpose

`qed_cxt.c` implements the QED context manager for connection contexts, task contexts, SRQ contexts, ILT layout/allocation, Searcher T2 memory, timer resources, and CID lifecycle. It translates PF personality parameters into per-protocol CID/TID counts, computes the ILT client layout, allocates DMA-backed shadow pages, initializes runtime hardware registers, and exposes lookup/allocation helpers used by upper driver layers.

## Important APIs/data structures

- `union conn_context`, `union type0_task_context`, and `union type1_task_context` define the largest per-connection and per-task context payloads used to size ILT entries.
- `struct src_ent` models Searcher free-list entries; `qed_cxt_src_t2_alloc()` allocates pages and links entries through big-endian physical pointers.
- `qed_cxt_mngr_alloc()`, `qed_cxt_tables_alloc()`, `qed_cxt_mngr_free()`, and `qed_cxt_mngr_setup()` own context-manager lifecycle.
- `qed_cxt_cfg_ilt_compute()` is the main sizing routine. It fills `struct qed_ilt_client_cfg` blocks for CDUC, CDUT, QM, SRC, TM, and TSDM based on `p_hwfn->p_cxt_mngr`.
- `qed_cxt_set_pf_params()` maps QED personalities to protocol resource counts. Ethernet, RDMA, FCoE, iSCSI, and NVMe/TCP paths configure different CID/TID segments.
- `_qed_cxt_acquire_cid()`, `qed_cxt_acquire_cid()`, `_qed_cxt_release_cid()`, and `qed_cxt_release_cid()` maintain per-protocol PF/VF CID bitmaps.
- `qed_cxt_get_cid_info()`, `qed_cxt_get_tid_mem_info()`, and `qed_cxt_get_task_ctx()` expose allocated context memory to callers.
- `qed_cxt_dynamic_ilt_alloc()` and `qed_cxt_free_proto_ilt()` handle RoCE-oriented on-demand ILT page allocation and cleanup.

## Control flow

The normal setup flow is: allocate `qed_cxt_mngr`, set PF parameters, compute ILT lines, allocate ILT/SRC/CID tables, reset acquisition maps, then initialize common and PF hardware runtime registers. `qed_cxt_cfg_ilt_compute()` first resets stale ILT block sizes, gets PF start line from the resource allocator, calculates CDU/QM/SRC/TM counts, and advances a shared ILT line cursor for active clients. It validates the final line count against `RESC_NUM(p_hwfn, QED_ILT)`.

Hardware init is split into common and PF phases. `qed_cxt_hw_init_common()` writes CDU sizing and parser defaults. `qed_cxt_hw_init_pf()` initializes QM, CM, DQ range registers, CDU task segment offsets, ILT bounds and entries, Searcher free-list registers, timer scan configuration, and parser FCoE task limits.

CID acquisition finds the first zero bit in the matching PF or VF `qed_cid_acquired_map`, marks it, and returns the absolute CID. Release validates that the CID belongs to a known acquired range before clearing the bit. Context lookup converts a CID/TID into an ILT line plus an offset within that DMA page.

Dynamic ILT allocation selects the client/block by element type, computes the target line, serializes allocation through `p_cxt_mngr->mutex`, allocates a coherent page, writes a valid ILT entry through DMAE, and performs RoCE parser updates for connection contexts.

## Dependencies

This file depends on QED hardware and firmware interfaces from `qed.h`, `qed_cxt.h`, `qed_dev_api.h`, `qed_hsi.h`, `qed_hw.h`, `qed_init_ops.h`, `qed_rdma.h`, `qed_reg_addr.h`, and `qed_sriov.h`. Kernel dependencies include bitmap operations, DMA coherent allocation, alignment helpers, log2 helpers, PCI device handles, mutexes, errno values, and slab allocation. It also relies on macros and helpers such as `STORE_RT_REG`, `STORE_RT_REG_AGG`, `SET_FIELD`, `RESC_START`, `RESC_NUM`, `QED_IS_RDMA_PERSONALITY`, `qed_qm_pf_mem_size()`, `qed_qm_pf_rt_init()`, `qed_dmae_host2grc()`, `qed_ptt_acquire()`, and `qed_wr()`.

## Integration points

The context manager is rooted at `p_hwfn->p_cxt_mngr` and consumes `p_hwfn->pf_params`, `hw_info.personality`, `qm_info`, SR-IOV info, and resource allocator values. It feeds hardware runtime init arrays through `STORE_RT_REG*`, updates parser and DORQ registers directly for dynamic RDMA cases, and feeds PF update behavior indirectly through allocated context memory. RDMA paths use dynamic ILT for connection, task, and SRQ/XRC SRQ memory; storage personalities use force-load task memory accessors for FCoE/iSCSI/NVMe/TCP.

## Risks

- ILT sizing is alignment-sensitive. Incorrect `real_size_in_page`, page-size, or start-line calculations can corrupt hardware register programming.
- Several paths assume symmetric VF resources and consecutive VF numbering from SR-IOV info.
- Dynamic ILT support is explicitly RoCE-oriented; extending it to other protocols requires revisiting element-size, parser, and cleanup assumptions.
- `qed_cxt_free_ilt_range()` iterates with `< shadow_end_line`, so boundary correctness is important when freeing exact-page ranges.
- CID bitmap operations are not visibly protected by a lock here; callers must not race acquisition/release for the same map unless external serialization exists.
- `qed_cxt_get_task_ctx()` computes pointers from ILT shadow memory and depends on previous allocation and valid `tid` bounds.

## Test/build signals

This is kernel driver code, so build signals come from compiling the QED driver with Ethernet, RDMA, FCoE, iSCSI, NVMe/TCP, and SR-IOV combinations enabled. Runtime signals include successful PF load, no `DP_NOTICE` messages for ILT excess or CID exhaustion, valid DORQ/CDU/ILT/QM runtime init programming, successful RDMA dynamic allocation, and storage task context access. Stress tests should cover many CID acquire/release cycles, VF resource allocation, low-ILT-resource scenarios, and DCB/QM reconfiguration paths that call `qed_qm_init_pf()` or `qed_qm_reconf()`.
