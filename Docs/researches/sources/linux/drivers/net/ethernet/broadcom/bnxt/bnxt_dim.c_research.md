# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_dim.c

## Purpose
`bnxt_dim.c` implements the deferred work callback that applies dynamic interrupt moderation updates for bnxt RX completion rings using the kernel DIM framework.

## Important APIs/Data Structures
The public entry point is `bnxt_dim_work(struct work_struct *work)`, declared in `bnxt.h`. It operates on `struct dim`, `struct bnxt_cp_ring_info`, `struct bnxt_napi`, and `struct dim_cq_moder`.

The callback retrieves the desired moderation profile with `net_dim_get_rx_moderation(dim->mode, dim->profile_ix)`. It writes the selected microsecond and packet thresholds into `cpr->rx_ring_coal.coal_ticks` and `cpr->rx_ring_coal.coal_bufs`.

## Control Flow
The work item is embedded in `struct dim`. `bnxt_dim_work()` uses `container_of()` to recover the owning `struct bnxt_cp_ring_info`, then the containing `struct bnxt_napi`. It computes the current RX moderation profile, updates the completion ring's RX coalescing settings, calls `bnxt_hwrm_set_ring_coal(bnapi->bp, bnapi)` to program firmware/hardware, and resets `dim->state` to `DIM_START_MEASURE`.

## Dependencies
The file depends on `<linux/dim.h>`, Broadcom HSI constants, and `bnxt.h`. The actual hardware programming is delegated to `bnxt_hwrm_set_ring_coal()`, which is declared in `bnxt.h` and implemented elsewhere.

## Integration Points
NAPI/RX polling code elsewhere schedules DIM work after measuring traffic. Debugfs exposes the same `struct dim` fields for inspection. Ring coalescing state integrates with `struct bnxt_cp_ring_info::rx_ring_coal` and the HWRM ring coalescing command path.

## Risks
The function assumes the `work_struct` belongs to a live `struct dim` embedded in a live completion ring and NAPI object. Device teardown must cancel or flush DIM work before freeing those objects.

Only RX moderation is handled here; TX moderation is not updated by this callback. Firmware programming errors from `bnxt_hwrm_set_ring_coal()` are ignored, so failed coalescing updates are not surfaced by this function.

## Test/Build Signals
Build coverage requires DIM support and the `bnxt_hwrm_set_ring_coal()` symbol. Runtime signals include DIM state transitions back to `DIM_START_MEASURE`, changed RX coalescing values under traffic, successful HWRM ring coalescing updates, and matching debugfs DIM output.
