# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/wc.c

## Purpose
`wc.c` probes whether write-combining doorbell writes work correctly for an mlx5 device. It builds a temporary CQ and SQ, posts NOP WQEs through the device's UAR mapping, polls completions, and records whether WC can be used.

## Important APIs And Data Structures
- `struct mlx5_wc_cq` holds a core CQ object, a `mlx5_cqwq`, a work-queue control block, and a command-interface page pointer.
- `struct mlx5_wc_sq` holds SQ state, the SQ number, doorbell record, UAR map, producer index, and backing `mlx5_wq_cyc`.
- Constants `TEST_WC_NUM_WQES`, `TEST_WC_LOG_CQ_SZ`, and `TEST_WC_SQ_LOG_WQ_SZ` size the synthetic queues.
- Helpers create/destroy CQs and SQs, post NOPs, copy WQEs to MMIO, poll CQEs, and expose `mlx5_wc_support_get()`.

## Control Flow
CQ setup allocates a completion work queue with `mlx5_cqwq_create()`, fills CQC fields, creates the CQ in firmware, and stores the command-interface page pointer. SQ setup allocates a cyclic WQ, populates SQC fields with CQ number and UAR page, creates the SQ, moves it from reset to ready, and records the doorbell pointer.

The test path posts a sequence of NOP WQEs. `mlx5_wc_post_nop()` writes WQEs to host memory, updates the SQ doorbell record, emits a write memory barrier, and copies a WQE to the UAR/MMIO aperture using either architecture-specific vectorized copy or the generic IO write path. `mlx5_wc_poll_cq()` loops until all test completions appear or the timeout expires, validating CQ ownership and opcode. The result is stored in `mdev->wc_state` and later returned by `mlx5_wc_support_get()`.

## Dependencies
- mlx5 work queue helpers from `wq.h` and mlx5 core command APIs for CQ/SQ creation and modification.
- MMIO helpers from `linux/io.h`, polling helpers from `linux/iopoll.h`, and clock/timing utilities.
- Optional ARM SIMD/NEON support for accelerated 64-bit copy to the WC-mapped UAR.

## Integration Points
- Core device initialization can call the test to decide whether WC doorbells are safe for later fast paths.
- SQ/CQ object lifetimes integrate with firmware object commands and the common mlx5 work-queue allocator.
- The resulting support bit affects later mlx5 send-queue doorbell behavior outside this file.

## Risks
- The test manipulates real hardware objects; cleanup ordering must destroy SQs, CQs, and work queues on every partial-failure path.
- Doorbell ordering depends on barriers and correct MMIO copy semantics, especially on weakly ordered architectures.
- Polling timeouts can misclassify support if firmware is slow or if CQ ownership/opcode handling regresses.
- Architecture-specific vector copy must preserve alignment and not run when SIMD state is unavailable.

## Test/Build Signals
- Build signals include architecture conditionals for ARM NEON/SIMD and mlx5 core object support.
- Runtime signals are the WC support result, CQ poll timeout errors, and firmware command failures while creating or transitioning test objects.
- Useful validation is boot/probe coverage on systems with WC-capable and WC-incapable UAR mappings.
