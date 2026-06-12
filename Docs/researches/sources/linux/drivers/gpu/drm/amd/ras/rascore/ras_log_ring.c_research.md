# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.c

## Purpose
`ras_log_ring.c` implements an in-memory RAS log store for ECC/error events. It uses a mempool and radix tree keyed by sequence numbers to retain batches of `ras_log_info` records that can later be queried and converted to CPER.

## Important APIs/Data Structures
Public APIs include `ras_log_ring_sw_init/fini`, batch tag create/destroy, `ras_log_ring_add_log_event`, `ras_log_ring_get_batch_records`, and `ras_log_ring_get_batch_overview`. Core state is `struct ras_log_ring`: mempool, radix tree, spinlock, monotonic batch id, deletion cursor, and logged count. Batch seqnos pack batch id and sub-seqno with `BATCH_IDX_TO_TREE_IDX`.

## Control Flow
Init creates a preallocated mempool and radix tree. Adding a log allocates a record, trims old data if the pool/count is near capacity, fills timestamp/event/ACA data, creates a sequence number, and inserts into the radix tree. Batch tags reserve a batch id and timestamp. Delete/clear functions walk batches and free records. Query retrieves up to `MAX_RECORD_PER_BATCH` records for a batch.

## Dependencies
It depends on `ras.h`, `ras_core_status.h`, `ras_log_ring.h`, mempool, radix tree, spinlocks, and core device/system-info helpers.

## Integration Points
RAS event producers add records here; `ras_cper.c` consumes batches. RMA events synthesize ACA registers and encode socket id into IPID.

## Risks
Count and radix tree mutations must stay spinlock-protected. `ras_log_ring_get_batch_overview()` reads counters without locking. Capacity is expressed as bytes-sized constants but used as mempool object count, which should be checked against intended memory use.

## Test/Build Signals
Tests should cover batch tag sequencing, sub-seqno overflow, pool exhaustion trimming, RMA synthetic register fields, deletion cursor behavior, and CPER query compatibility.
