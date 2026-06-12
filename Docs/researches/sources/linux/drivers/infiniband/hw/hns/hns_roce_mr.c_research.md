# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_mr.c

## Purpose

`hns_roce_mr.c` implements memory registration, deregistration, fast registration memory regions, and the common memory translate region (MTR) machinery used to describe user or kernel buffers to HNS RoCE hardware. It manages MR keys, MPT hardware contexts, PBL/MTT mappings, adaptive page-size selection, direct versus multi-hop addressing, and scatter-gather remapping for fast MRs.

## Important APIs/Data Structures

- `hns_roce_get_dma_mr()`, `hns_roce_reg_user_mr()`, `hns_roce_rereg_user_mr()`, `hns_roce_dereg_mr()`, `hns_roce_alloc_mr()`, and `hns_roce_map_mr_sg()` are the RDMA MR verbs exported through device ops.
- `hns_roce_init_mr_table()` initializes the MTPT ID allocator bounds from device capabilities.
- `alloc_mr_key()` / `free_mr_key()` allocate an IDA-backed key and pin the corresponding MTPT HEM table entry.
- `hns_roce_mr_enable()` writes an MPT mailbox through `hr_dev->hw->write_mtpt()` or `frmr_write_mtpt()` and creates the hardware MPT context.
- `struct hns_roce_mr` stores key, PD, IOVA, size, access flags, type, page count, PBL hop count, and the `hns_roce_mtr` backing the PBL.
- `struct hns_roce_mtr`, `struct hns_roce_buf_attr`, and `struct hns_roce_hem_cfg` describe memory regions, page shifts, base-address table layout, direct mode, and multi-hop MTT lists.
- `key_to_hw_index()` and `hw_index_to_key()` convert between software keys and hardware MTPT indexes.

## Control Flow

DMA MR creation allocates a zeroed MR, marks it as `MR_TYPE_DMA`, allocates a key, enables the MPT, and publishes the same key as lkey/rkey. User MR registration rejects DMA handles, allocates an MR, stores IOVA/length/PD/access, allocates a key, creates a PBL MTR from user memory, enables the MPT, and returns the lkey/rkey. Deregistration optionally invokes a hardware-specific dereg hook, destroys the hardware MPT if enabled, frees PBL/MTR resources, frees the key, and releases the MR object.

Reregistration verifies the MR is enabled, queries and destroys the existing MPT, updates IOVA/size/PD/access according to the requested flags, optionally rebuilds the PBL, writes a rereg MPT image, and recreates the hardware context. On success it returns `NULL` per the rereg API convention; on failure it records a DFX error and returns an error pointer.

FRMR allocation creates an `MR_TYPE_FRMR` with fixed hop/page assumptions, allocates a key and an MTT-only PBL, enables the MPT, and sets the advertised length. `hns_roce_map_mr_sg()` checks offset/page-size constraints, collects DMA pages with `ib_sg_to_pages()`, updates the MTR region metadata, maps pages into MTT entries, and records the chosen page size.

MTR creation either records an MTT-only object or allocates user/kernel backing buffers, optionally chooses a better page shift and hop count, initializes region counts and offsets, allocates direct or multi-hop MTT tables, then maps DMA pages into the MTT. Destruction releases the HEM list and user/kernel buffers.

## Dependencies

This file depends on RDMA umem APIs (`ib_umem_get`, `ib_umem_release`, `ib_umem_find_best_pgsz`, `ib_umem_num_dma_blocks`, `ib_sg_to_pages`), HNS command mailbox helpers, HEM table/list helpers, HNS buffer allocation helpers, IDA allocation, DMA-address arrays, and tracepoints from `hns_roce_trace.h`. Hardware-specific MPT layout is supplied by `hr_dev->hw->write_mtpt()`, `frmr_write_mtpt()`, `rereg_write_mtpt()`, and optional `dereg_mr()`.

## Integration Points

The main device ops in `hns_roce_main.c` expose this file's MR verbs. QP and SRQ buffer allocation also depend on `hns_roce_mtr_create()`, `hns_roce_mtr_destroy()`, `hns_roce_mtr_map()`, and `hns_roce_mtr_find()` to back WQE, SGE, index, and PBL memory. Resource tracking reads MR fields such as PBL hop number and page shifts. Tracepoints emit MR and buffer-attribute data for debugging.

## Risks

- MR key/index conversion must remain consistent with hardware table indexing and the reserved MTPT range.
- Adaptive page-size and hop-count selection can fail on unsupported page-size capabilities or very large PBLs.
- Direct addressing requires contiguous DMA pages; the split-huge-page path explicitly validates continuity.
- Reregistration destroys the old MPT before building the new one, so failure can leave an MR disabled or partially reconfigured.
- Fast MR mapping relies on caller-provided `ibmr->page_size` and aligned scatterlist offsets.
- The local source includes an apparent duplicate `return 0;` in `get_best_page_shift()`, harmless but a sign that this corpus should be compiled rather than only inspected.

## Test/Build Signals

Build should cover normal MR, DMA MR, FRMR, and reregistration ops. Runtime validation should include user MR registration/deregistration, large and non-page-aligned user buffers, rereg with PD/access/translation changes, `ib_alloc_mr()` plus `ib_map_mr_sg()`, and error-injection paths around umem pinning, HEM allocation, mailbox MPT creation, and page-size capability selection. Useful signals are clean `trace_hns_mr`/`trace_hns_buf_attr` output, no DFX MR registration/rereg increments on success, and no leaked MTPT IDs after repeated failures.
