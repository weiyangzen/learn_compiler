# Research: sources/linux/drivers/s390/scsi/zfcp_qdio.h

## Purpose

`zfcp_qdio.h` declares QDIO queue state and inline helpers for constructing zfcp FSF requests in QDIO storage-block address lists. It abstracts SBAL/SBALE indexing, request initialization, chaining metadata, scatterlist sizing, data division, and SBAL count fields.

## Important APIs and Data Structures

`struct zfcp_qdio` stores response and request queues, the next request queue index, free SBAL count, queue accounting fields, locks, wait queue, tasklets, request timer, adapter pointer, and max SBALE limits. `struct zfcp_qdio_req` stores per-request SBAL type, first/last/limit indexes, current SBALE, number of SBALs, and outbound queue usage.

Inline helpers include `zfcp_qdio_sbale_req()`, `zfcp_qdio_sbale_curr()`, `zfcp_qdio_req_init()`, `zfcp_qdio_fill_next()`, `zfcp_qdio_set_sbale_last()`, `zfcp_qdio_sg_one_sbale()`, `zfcp_qdio_skip_to_last_sbale()`, `zfcp_qdio_sbal_limit()`, `zfcp_qdio_set_data_div()`, `zfcp_qdio_real_bytes()`, and `zfcp_qdio_set_scount()`.

## Control Flow

Request initialization starts at the current free request queue index, reserves a bounded SBAL window, writes the request ID into SBALE zero, sets command flags and SBAL type, and optionally places the first data block in the next SBALE. Later helpers fill additional entries, mark the last entry, restrict SBAL count for limited commands, record data-division counts in the first element, and set the multi-buffer `scount` value before submission.

## Dependencies

The header depends on Linux interrupt definitions, s390 QDIO structures, scatterlists, DMA address conversion helpers, page size constants, and QDIO/SBAL flag definitions. It is included by the shared driver definitions and by FSF/QDIO implementation files.

## Integration Points

`zfcp_fsf.c` uses these helpers to encode QTCBs, status read buffers, CT/ELS scatterlists, SCSI data, protection data, aborts, and task-management requests. `zfcp_qdio.c` implements the non-inline chaining and scatterlist packing functions that build on the same request state. Adapter capability discovery sets the max SBALE values consumed here.

## Risks

The helpers assume callers hold the request queue lock from request initialization through submission. Many indexes wrap modulo `QDIO_MAX_BUFFERS_PER_Q`; incorrect limits can overwrite unrelated requests. `zfcp_qdio_fill_next()` asserts it is not crossing into another SBAL, so callers must choose the scatterlist path for chained data. Data-division and `scount` fields must match the actual SBAL layout for hardware multi-buffer mode.

## Test and Build Signals

Build signals include successful resolution of QDIO buffer element fields and scatterlist helpers. Runtime signals include correct request IDs in response completions, no SBAL overrun warnings, successful single-SBAL and chained CT/ELS requests, SCSI I/O with and without protection data, and correct behavior in both data-router and legacy queue modes.
