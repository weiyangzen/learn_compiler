# Research: sources/linux/drivers/soc/fsl/qbman/qman_test_stash.c

## Purpose
This file implements a multi-CPU QMan stashing test. It builds a ring of per-CPU hot-potato handlers, each with receive and transmit frame queues, then repeatedly forwards one DMA-mapped frame across CPUs while validating frame data and exercising dequeue stashing.

## Important APIs/Data Structures
Core structures are `struct hp_handler`, which embeds Rx/Tx `struct qman_fq` objects plus mixers, DMA address, frame pointer, FQIDs, and CPU identity, and `struct hp_cpu`, which tracks per-CPU handler lists. Static state includes `hp_cpu_list`, `special_handler`, `loop_counter`, a cache-aligned handler slab, frame buffers, DMA mapping data, and a wait queue. Constants define two handlers per CPU, eight loops, and an 80-word frame.

## Control Flow
`qman_test_stash()` skips on single-CPU systems, creates the handler slab, allocates and DMA maps frame data, creates per-CPU handlers via helper kthreads, assigns linked FQIDs and mixer values in phase 2, initializes FQs on their owning CPUs in phase 3, sends the first frame from the special handler's CPU, waits for the special callback to see `HP_LOOPS`, then unmaps data and destroys handlers on all CPUs.

## Dependencies
The test depends on QMan portal affinity, `qman_dma_portal`, `qman_get_qm_portal_config()`, DMA mapping APIs, kthreads, SMP callbacks, cacheline size, QMan stashing fields in FQD context A, dynamic FQID allocation, and DQRR callbacks. It also depends on at least two online CPUs.

## Integration Points
`qman_test.c` invokes this test when `CONFIG_FSL_QMAN_TEST_STASH` is enabled. It stresses the core QMan implementation in `qman.c`, portal assignment from `qman_portal.c`, and DMA device selection via `qman_dma_portal`.

## Risks
Several failure paths return without full cleanup of already allocated handlers, FQIDs, slab, or DMA mappings. The test uses wait queues without timeout, so callback loss can hang. It assumes handler initialization runs on the intended CPU and validates that with `smp_processor_id()`. The frame buffer allocation over-allocates four words and aligns to 64 bytes, which is intentional but easy to break if size assumptions change.

## Test/Build Signals
Success logs handler creation, first frame send, final frame receipt, and `qman_test_stash(): Finished`. Skip on one CPU is expected. Failures report DMA mapping, FQ creation/init, frame corruption, bad frame address, or enqueue failures and usually trigger `WARN_ON(1)`.
