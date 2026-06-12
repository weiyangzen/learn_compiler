# Research: sources/linux/drivers/infiniband/ulp/iser/iser_memory.c

## Purpose

`iser_memory.c` handles iSER initiator DMA mapping, fast memory registration, local DMA-key shortcuts, T10-PI signature registration, and protection status reporting. It prepares the remote keys and SGEs that `iser_initiator.c` publishes in iSER headers and later unregisters or recycles after task completion.

## Important APIs/Data Structures

- Exported functions: `iser_reg_comp()`, `iser_dma_map_task_data()`, `iser_dma_unmap_task_data()`, `iser_reg_mem_fastreg()`, `iser_unreg_mem_fastreg()`, and `iser_check_task_pi_status()`.
- Fast registration pool helpers pull and return `struct iser_fr_desc` from `ib_conn->fr_pool`.
- `iser_reg_dma()` uses the PD local DMA lkey and optional unsafe global rkey for single-entry DMA mappings when full registration is unnecessary.
- `iser_fast_reg_mr()` prepares `IB_WR_REG_MR` and optional local invalidation.
- `iser_reg_sig_mr()` prepares `IB_WR_REG_MR_INTEGRITY` with `ib_sig_attrs` for T10-DIF operations.

## Control Flow

DMA mapping starts by marking the task direction active and mapping the command data SG list with `ib_dma_map_sg()`. If the SCSI command has protection SG entries, the protection list is mapped in the same DMA direction; failure rolls back the data mapping.

Registration chooses a shortcut when the mapped data has one DMA entry, the request is all immediate or `always_register` is disabled, and the SCSI protection operation is normal. Otherwise it obtains a fastreg descriptor from the pool. Normal protection operations call `iser_fast_reg_mr()` to update the MR rkey, map the SG list, and chain registration before the send WR. Protection operations call `iser_reg_sig_mr()` to configure wire/memory DIF domains, set check masks, map data plus protection SG lists, and build an integrity registration WR.

Unregistration checks signature MR status before pool return when the descriptor was PI protected, clears `sig_protected`, and returns the descriptor to the connection pool. Protection status checks query the signature MR, translate RDMA signature error type into SCSI protection status bits, and calculate the failing sector.

## Dependencies

The file depends on RDMA verbs memory registration APIs (`ib_alloc_mr` users are in `iser_verbs.c`, registration use is here), DMA mapping APIs, SCSI protection metadata helpers, scatterlists, and the shared iSER structures in `iscsi_iser.h`.

## Integration Points

- `iser_initiator.c` calls mapping and registration before posting command/Data-Out sends and calls unregistration/unmap during task finalization.
- `iser_verbs.c` allocates the fast registration descriptors and MRs consumed here.
- `iscsi_iser.c` calls `iser_check_task_pi_status()` through the transport protection callback.
- Registration WRs are chained into `iser_tx_desc` so `iser_post_send()` can submit local invalidation, MR registration, and send in order.

## Risks

- The fastreg pool getter assumes the pool has available entries; exhaustion would become a list misuse rather than a graceful allocation failure.
- Single-DMA-entry shortcut returns no `reg->desc`, so unregister paths must tolerate `NULL` descriptors.
- T10-PI signature MRs must be checked before descriptor reuse even on timeout/error paths; missing this check can hide integrity errors or poison the pool.
- Local invalidation is conditional on MR `need_inval`; stale state may cause remote-key reuse bugs.
- Protection error code mapping is subtle: guard/reference/application tag errors map to libiscsi-visible values and sectors.

## Test/Build Signals

- Build coverage requires RDMA integrity APIs (`ib_map_mr_sg_pi`, `ib_check_mr_status`) and SCSI protection helpers.
- Runtime validation should include normal DMA-key shortcut commands, multi-SG fast registration, protection insert/strip/pass operations, task timeout cleanup, and PI error injection.
- Successful command completion should leave task registrations returned to `fr_pool` and DMA mappings unmapped exactly once.
