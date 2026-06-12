# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.h

## Purpose
`ras_log_ring.h` declares the in-memory RAS log ring API and shared log data types. It is the bridge between error producers and CPER generation.

## Important APIs/Data Structures
Important definitions are `MAX_RECORD_PER_BATCH`, `RAS_LOG_SEQNO_TO_BATCH_IDX`, `enum ras_log_event`, `struct ras_aca_reg`, `struct ras_log_info`, `struct ras_log_batch_tag`, `struct ras_log_ring`, and `struct ras_log_batch_overview`. The API covers sw init/fini, batch tag lifecycle, log insertion, batch record retrieval, and overview retrieval.

## Control Flow
The header has no runtime flow. It defines the sequence-number/batch model that `ras_log_ring.c` implements and `ras_cper.c` consumes.

## Dependencies
It includes `ras_aca.h` for `ACA_REG_MAX_COUNT`. Consumers also need kernel radix tree, spinlock, and mempool types through the broader include chain.

## Integration Points
`ras_log_ring.c` implements it, `ras_cper.c` reads `struct ras_log_info`, and core software init/fini manages the log ring lifecycle.

## Risks
The sequence number layout dedicates low 8 bits to sub-record number; it must remain compatible with `MAX_RECORD_PER_BATCH` and CPER batch handling. The event enum drives CPER type mapping, so new events need explicit handling.

## Test/Build Signals
Build should catch ACA register count mismatches. Tests should verify event-to-CPER behavior for every `ras_log_event` value and batch sequence extraction.
