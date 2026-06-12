# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.c

## Purpose

This file provides CN20K-specific NIC hardware operations. It implements updated AF/PF/VF mailbox interrupt handling, PF-VF mailbox interrupt registration/enabling/disabling, CN20K TC MCAM priority allocation and compaction helpers, CN20K NPA aura/pool initialization, CN20K SQ context initialization, and the CN20K `dev_hw_ops` table.

## Important APIs/Data Structures

- `cn20k_pfaf_mbox_intr_handler()` and `cn20k_vfaf_mbox_intr_handler()` handle AF-to-PF and PF-to-VF mailbox interrupts.
- `cn20k_pfvf_mbox_intr_handler()`, `cn20k_register_pfvf_mbox_intr()`, `cn20k_enable_pfvf_mbox_intr()`, and `cn20k_disable_pfvf_mbox_intr()` manage PF-side VF mailbox interrupts across four vectors.
- TC helpers include `cn20k_tc_alloc_entry()`, `cn20k_tc_free_mcam_entry()`, `cn20k_tc_update_mcam_table_add_req()`, and `cn20k_tc_update_mcam_table_del_req()`.
- Queue helpers include `cn20k_aura_aq_init()`, `cn20k_pool_aq_init()`, and `cn20k_sq_aq_init()`.
- `cn20k_hw_ops` installs CN20K mailbox, SQ, LMTST, aura, pool, and refill callbacks; `cn20k_init()` assigns it.

## Control Flow

Mailbox interrupt handlers read and clear interrupt status registers, synchronize mailbox bounce buffers, inspect mailbox headers, queue the appropriate mailbox work item if messages are present, and emit trace events. PF-VF registration allocates four `pf_irq_data` structures, maps each interrupt vector to the correct status register/start index/device count, registers IRQs, stores devid pointers, and finally enables interrupts for the configured VF count.

TC allocation first assigns hardware priority: explicit priorities up to 125 use hardware priority directly, while PF/VF defaults use 127/126. It asks AF for an MCAM entry, records returned entry and key type, and later add/delete update helpers shift compatible X2/X4 entries to preserve priority order and save MCAM space. Mixed X2/X4 ranges are treated as not shiftable.

NPA initialization allocates flow-control memory for auras, writes CN20K aura/pool contexts, sets backpressure fields for RQ auras, and creates page pools for receive pools. SQ initialization writes a CN20K NIX AQ SQ context similar to CN10K but through CN20K mailbox message types.

## Dependencies

- Includes `otx2_common.h`, `otx2_reg.h`, `otx2_struct.h`, and `cn10k.h`.
- Reuses CN10K LMTST flush, aura free pointer, refill, and DWRR weight helpers.
- Depends on PCI IRQ APIs, mailbox workqueues, tracepoints, NPA/NIX CN20K admin queue messages, page pool APIs, TC flow lists, and optional DCB queue-to-PFC mapping.

## Integration Points

- PF/VF probe code calls `cn20k_init()` on CN20K hardware to switch hardware ops.
- Mailbox core workqueues process messages queued by these interrupt handlers.
- TC flower offload code uses CN20K-specific MCAM allocation/update/free routines for priority-aware rule layout.
- Queue configuration in `otx2_common.c` calls through `hw_ops` to CN20K aura, pool, and SQ init callbacks.

## Risks

- IRQ registration failure after some vectors are registered does not visibly unwind already requested IRQs in this function, so callers must handle partial setup carefully.
- TC entry shifting assumes list order, key type compatibility, and counter preservation are correct; a mistake can reorder or corrupt flow rules.
- Mixed X2/X4 MCAM entries cannot be shifted, reducing compaction and causing `-EINVAL` for some add operations.
- Aura backpressure fields differ from earlier hardware; wrong NIX block or DCB mapping can send backpressure to the wrong BPID.
- Page-pool creation failure after pool stack allocation must be paired with higher-level cleanup.

## Test/Build Signals

- Build signal: CN20K symbols compile into the PF object and `cn20k_init()` is exported.
- Runtime signal: CN20K devices use CN20K mailbox IRQ handlers, VF mailbox traffic works across all vectors, TC rules respect priority, and NPA/NIX queues initialize.
- Failure signal: missing mailbox replies, IRQ registration errors, TC rule shift errors, page-pool creation failures, or RX backpressure anomalies indicate this file's paths.
