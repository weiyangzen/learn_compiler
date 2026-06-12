# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.c

## Purpose
Implements a minimal Access ASO send queue and completion queue used by mlx5 features that operate on accelerated state objects, such as IPsec, flow meters, and MACsec. It owns queue allocation, firmware object creation, WQE construction/posting, and CQ polling.

## Important APIs/Data Structures
Public APIs are `mlx5_aso_create()`, `mlx5_aso_destroy()`, `mlx5_aso_get_wqe()`, `mlx5_aso_build_wqe()`, `mlx5_aso_post_wqe()`, and `mlx5_aso_poll_cq()`. `struct mlx5_aso` stores producer/consumer counters, cyclic SQ, UAR mapping, SQ number, and embedded `struct mlx5_aso_cq`. `struct mlx5_aso_cq` wraps the CQ work queue, core CQ, device pointer, and workqueue control.

## Control Flow
Creation allocates the ASO object, creates a one-entry CQ, creates a cyclic SQ in reset state, transitions the SQ to ready, and returns the handle. Destroy reverses SQ and CQ teardown. Posting flow is explicit: caller obtains and clears a WQE, builds the control segment with opcode modifier and object ID, posts through the doorbell after DMA ordering barriers, then polls the CQ and advances consumer accounting.

## Dependencies
Depends on mlx5 workqueue helpers, core CQ/SQ firmware commands, bfreg/UAR mappings, timestamp mode helpers from `clock.h`, DMA and write memory barriers, and mlx5 CQE parsing helpers.

## Integration Points
Shared library for mlx5 accelerators that need ASO WQEs. It exposes WQE-level primitives rather than feature-specific operations, so higher-level modules provide the object ID, opcode modifier, ASO control data, and optional data segment.

## Risks
Ordering is critical: WQE contents, doorbell record, and UAR writes use `dma_wmb()` and `wmb()` before ringing. CQ overrun prevention depends on popping/updating CQ records before advancing `cc`. The CQ poll is a single immediate check and returns `-ETIMEDOUT` if no CQE is present, so callers need their own wait/retry policy. Error CQEs are logged but still lead to a zero return after diagnostics.

## Test/Build Signals
Build requires mlx5 transobj, CQ, WQ, and clock support. Runtime validation should create/destroy ASO queues, post WQEs with and without data, verify CQ completions, exercise real-time versus free-running SQ timestamp formats, and inspect error logging for malformed completions.
