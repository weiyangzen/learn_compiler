# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.h

## Purpose
This header defines the private interface and state for the Chelsio kTLS TX offload driver. It gathers Chelsio core headers, declares work-request size constants, connection open states, per-connection state, ULD state, and helpers for storing driver-private data in Linux TLS offload contexts.

## Important APIs/Data Structures
- `enum ch_ktls_open_state` records success, pending, and failure states for active-open and TCB setup.
- `struct chcr_ktls_info` is the central per-TX-connection object, holding socket, adapter, L2T, TID/ATID, key context, record counters, SCMD words, cached TCP state, queue/channel IDs, and close synchronization.
- `struct chcr_ktls_ctx_tx` is the compact TLS driver-state payload stored in `TLS_DRIVER_STATE_SIZE_TX`.
- `struct chcr_ktls_uld_ctx` stores adapter low-level info, active TID xarray, and detach state.
- `chcr_get_ktls_tx_info()`, `__chcr_get_ktls_tx_info()`, and `chcr_set_ktls_tx_info()` bridge Linux TLS contexts to Chelsio connection state.

## Control Flow
The header itself has no runtime control flow, but its helpers are used when `chcr_ktls.c` attaches a new TLS TX context, retrieves it during TX, and clears it during deletion or detach. `chcr_get_first_rx_qid()` fetches the first ULD RX queue from the adapter's KTLS ULD handle.

## Dependencies
The header depends on Chelsio adapter, CPL, TCB, L2T, ULD, CLIP, and crypto common definitions. It also assumes Linux TLS driver-state storage is large enough for `struct chcr_ktls_ctx_tx`, enforced with `BUILD_BUG_ON()`.

## Integration Points
The key integration point is `tls_context` driver-private storage for TX offload. The ULD context is accessed through `adap->uld[CXGB4_ULD_KTLS].handle`, tying the header's helpers directly to `cxgb4` ULD registration.

## Risks
State in `chcr_ktls_info` is shared across socket, TX path, CPL replies, and detach cleanup. Misuse of the TLS driver-state helpers can leave stale pointers in TLS contexts. `chcr_get_first_rx_qid()` returns `-1` if the ULD handle is unavailable; callers must treat that as a hard setup failure.

## Test/Build Signals
Compile-time checks should catch oversized TLS driver-private state. Runtime setup should fail cleanly if no KTLS ULD handle or RX queue is available. Successful tests should show TLS contexts gaining and clearing `chcr_ktls_info` without use-after-free during connection close and adapter detach.
