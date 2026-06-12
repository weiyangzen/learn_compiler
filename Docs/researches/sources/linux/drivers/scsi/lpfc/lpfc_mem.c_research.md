# Research: sources/linux/drivers/scsi/lpfc/lpfc_mem.c

## Purpose
Owns lpfc driver memory-pool setup, teardown, and DMA buffer allocation helpers. It creates the HBA-level mailbox, nodelist, RRQ, receive-buffer, NVMET, and safety pools used by mailbox, discovery, ELS, FCP, and SLI receive paths.

## Important APIs/Data Structures
Public helpers include `lpfc_mem_alloc_active_rrq_pool_s4`, `lpfc_mem_alloc`, `lpfc_nvmet_mem_alloc`, `lpfc_mem_free`, `lpfc_mem_free_all`, `lpfc_mbuf_alloc`, `__lpfc_mbuf_free`, `lpfc_mbuf_free`, `lpfc_nvmet_buf_alloc`, `lpfc_nvmet_buf_free`, `lpfc_els_hbq_alloc`, `lpfc_els_hbq_free`, `lpfc_sli4_rb_alloc`, `lpfc_sli4_rb_free`, `lpfc_sli4_nvmet_alloc`, `lpfc_sli4_nvmet_free`, `lpfc_in_buf_free`, and `lpfc_rq_buf_free`. Important structures include `struct lpfc_dma_pool`, `struct lpfc_dmabuf`, `struct hbq_dmabuf`, `struct rqb_dmabuf`, `LPFC_MBOXQ_t`, `struct lpfc_nodelist`, `struct lpfc_node_rrq`, and `struct lpfc_device_data`.

## Control Flow
`lpfc_mem_alloc` creates the main BPL DMA pool, preallocates a 64-entry safety pool, creates mailbox and nodelist mempools, then branches by SLI revision: SLI4 gets RRQ, header receive, and data receive pools, while older HBQ mode gets an HBQ pool. Optional XLane creates a device-data pool. On any failure, labels unwind allocations in reverse order. Free paths drain pending mailbox queues and active mailbox state, dispatch SLI4 config mailboxes to their special cleanup, destroy all pools, and free congestion, RX monitor, and IOCB lookup allocations. Buffer helpers allocate from DMA pools and either free directly, return to the safety pool under `hbalock`, repost RQ buffers, or return HBQ buffers through their configured callbacks.

## Dependencies
Depends on Linux mempool, slab, PCI DMA pools, coherent DMA, list handling, and spinlocks. It relies on lpfc SLI, SLI4, mailbox, HBQ, RQ, NVMe target, congestion, and logging helpers, including `lpfc_mbox_rsrc_cleanup`, `lpfc_sli4_mbox_cmd_free`, `lpfc_sli_hbqbuf_free_all`, `lpfc_sli4_rq_put`, and per-pool free callbacks.

## Integration Points
Mailbox code consumes `mbox_mem_pool` and `lpfc_mbuf_pool`; discovery consumes `nlp_mem_pool`; SLI receive paths consume HBQ/RQ buffers; NVMET paths consume the NVMET data buffer pool; XLane code consumes `device_data_mem_pool`; teardown coordinates with queued mailbox commands and SLI receive-buffer cleanup. `lpfc_mbox_rsrc_prep` and several ELS paths rely on `lpfc_mbuf_alloc` and `lpfc_mbuf_free` semantics.

## Risks
Pool unwind order must mirror allocation order to avoid leaks or double frees. The mbuf safety pool is protected by `hbalock`, and callers must choose `__lpfc_mbuf_free` only when the lock is already held. `lpfc_in_buf_free` intentionally returns early if HBQ is no longer in use, so callers must understand that buffer ownership is tied to HBQ lifecycle. `lpfc_rq_buf_free` reposts buffers under lock and falls back to a free callback on post failure; incorrect list handling can corrupt receive queues.

## Test/Build Signals
Build coverage should include SLI3 HBQ and SLI4 RQ configurations, NVMe target, and XLane. Runtime or fault-injection tests should force allocation failures at each pool creation point, verify reverse cleanup, stress priority mbuf allocation from the safety pool, repost RQ buffers after receive completion, free pending active/completed mailboxes during teardown, and confirm no leaks under module load/unload.
