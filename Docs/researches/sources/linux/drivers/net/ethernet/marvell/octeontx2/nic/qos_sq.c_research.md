# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/qos_sq.c

## Purpose
`qos_sq.c` manages the backing send queues used by QoS/HTB leaf classes. It allocates SQ aura/pool resources, initializes QoS SQs, flushes and disables SQ contexts, synchronizes NIX/NPA state, and frees SQ buffers.

## Important APIs/Data Structures
The public functions are `otx2_qos_get_qid()`, `otx2_qos_free_qid()`, `otx2_qos_enable_sq()`, and `otx2_qos_disable_sq()`. Internal helpers include `otx2_qos_sq_aura_pool_init()`, `otx2_qos_sq_free_sqbs()`, `otx2_qos_sqb_flush()`, `otx2_qos_ctx_disable()`, and `otx2_qos_nix_npa_ndc_sync()`. It uses `otx2_snd_queue`, `otx2_pool`, `otx2_qset`, and NPA/NIX mailbox AQ requests.

## Control Flow
Enabling a QoS SQ checks interface state, maps the logical QoS qid to the physical SQ index after non-QoS queues, initializes aura/pool contexts, allocates SQBs, returns pointers to hardware auras, and calls common SQ init. Disabling validates the queue, flushes pending SQB work, flushes the SMQ, synchronizes NIX/NPA NDC, cleans TX completions, disables SQ/aura/pool contexts through mailbox AQ writes, frees SQBs and queue memory, and releases aura/pool qmem.

## Dependencies
The file depends on common NIC allocation helpers, NIX/NPA mailbox context writes, CN10K LMTST capability checks, DMA page mapping/unmapping, and `otx2_txrx.h` cleanup helpers.

## Integration Points
`qos.c` calls these APIs when HTB leaf classes are allocated, removed, moved, or rebuilt. `otx2_cleanup_tx_cqes()` from `otx2_txrx.c` drains completions during disable. Hardware mailbox state must align with scheduler queue mappings maintained in `qos.c`.

## Risks
Failure handling must unwind partially allocated aura/pool/SQB state and reset mailbox messages. Disabling while the interface is down is skipped because common teardown owns SQ resources. Queue index arithmetic must distinguish non-QoS, QoS, and total TX queues. DMA unmap direction and page ownership must match the allocation path.

## Test/Build Signals
Build signals include common queue helpers and mailbox request structures resolving. Runtime signals include successful HTB leaf queue allocation, no SQB leaks after class deletion, no NIX/NPA sync errors, correct behavior when disabling under traffic, and no DMA debug warnings.
