# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.h

## Purpose
- Defines the SXGBE MTL programming contract used by the main driver and implemented by `sxgbe_mtl.c`.
- Collects MTL constants for scheduling algorithms, FIFO unit conversion, RX flow control, pass/error behavior, and TX/RX threshold encodings.

## Important APIs/Data Structures
- `struct sxgbe_mtl_ops` contains callbacks for global MTL init, TX/RX FIFO size programming, TX queue enable/disable, TX/RX MTL mode selection, dynamic RX DMA queue mapping, flow-control thresholds, and FEP/FUP toggles.
- `enum ttc_control` encodes TX threshold-control values from 64 to 512 bytes.
- `enum rtc_control` encodes RX threshold-control values from 64 to 128 bytes.
- `enum flow_control_th` encodes RX flow-control activation/deactivation threshold levels from 1K through 24K.
- `sxgbe_get_mtl_ops()` exposes the implementation callback table.

## Control Flow
- `sxgbe_main.c` calls `sxgbe_get_mtl_ops()` during hardware operation-table setup.
- The returned callbacks are later invoked during open, close, mode setup, and interrupt-driven threshold adjustments.
- This header itself has no runtime control flow; it defines the constants that determine how callers encode MTL register updates.

## Dependencies
- Uses kernel bit helpers such as `BIT()` through headers included by consumers.
- Depends on `sxgbe_reg.h` at implementation sites for actual register offsets and bit locations not defined here.
- Assumes callers and implementers agree that FIFO sizes are expressed in bytes and divided by 256 before register encoding.

## Integration Points
- Shared by `sxgbe_mtl.c` and `sxgbe_main.c` as the boundary between generic driver sequencing and MTL register manipulation.
- MTL store-and-forward constants are split: TX/RX SFMODE bits live in `sxgbe_reg.h`, while threshold/control encodings live here.
- The dynamic RX queue mapping constant `RX_QUEUE_DYNAMIC` is consumed by the MTL implementation to program RX queue to DMA channel mapping registers.

## Risks
- Several constants such as `ETS_WRR`, `ETS_RST`, and `RAA_SP` are mask-like values, not pure enum IDs; incorrect caller usage can make switch comparisons or bit operations hard to reason about.
- No compile-time validation ties `struct sxgbe_mtl_ops` callbacks to queue counts or FIFO-size ranges.
- The header exposes low-level register encodings directly, so callers can pass unsupported combinations without type safety.

## Test/Build Signals
- A build failure in `sxgbe_mtl.c` or `sxgbe_main.c` would catch callback signature drift.
- Runtime validation is through successful MTL initialization, TX queue enablement, threshold changes, and sustained traffic under store-and-forward or threshold mode.
