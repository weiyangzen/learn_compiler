# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.c

## Purpose
This file implements the Chelsio kTLS transmit offload upper-layer driver for `cxgb4`. It registers `CXGB4_ULD_KTLS`, installs TLS device callbacks, creates per-TLS-connection adapter state, programs a non-offload TCP control block used by the hardware packet engine, and converts outgoing kTLS skbs into Chelsio work requests.

## Important APIs/Data Structures
- `chcr_ktls_dev_add()` and `chcr_ktls_dev_del()` are the TLS core integration callbacks for adding and deleting a TX offload context.
- `chcr_ktls_xmit()` is the ULD TX handler for TLS offloaded skbs.
- `chcr_ktls_info` stores the socket, adapter, L2T entry, TID/ATID, key context, record number, SCMD fields, cached TCP sequence/ACK/window state, and open/close synchronization.
- `chcr_ktls_uld_ctx` stores the low-level Chelsio info, an xarray of active TIDs, and detach state.
- `work_handlers[]` dispatches `CPL_ACT_OPEN_RPL` and `CPL_SET_TCB_RPL`.

## Control Flow
Module init registers `chcr_ktls_uld_info` with `cxgb4_register_uld()`. On adapter add/up, the driver creates a ULD context and links it on `uld_ctx_list`. `tls_dev_add` allocates `chcr_ktls_info`, saves AES-GCM keys and GHASH state, resolves neighbor/L2T state, sends an active-open request to allocate a TCB, waits for completion, then initializes TCB fields for bypass/non-offload TX.

Transmit starts in `chcr_ktls_xmit()`. It validates the TLS context, selects the Ethernet TX queue, optionally emits TCP option-only packets, looks up the TLS record under the kTLS TX context lock, updates TCB TCP fields, then chooses among plaintext, short-record AES-CTR, complete-record AES-GCM, full-record replay for partial tails, or software fallback through `tls_encrypt_skb()`.

Device down/detach marks the ULD context detached, walks `tid_list`, clears L2T/CLIP/TID resources, frees per-connection state, and drops module references.

## Dependencies
This file depends on Linux kTLS (`tls_get_ctx()`, `tls_offload_ctx_tx()`, `tls_get_record()`, `tls_encrypt_skb()`), Chelsio `cxgb4` ULD, TID, L2T, CLIP, CPL, SGE TX queue, and crypto AES helper APIs. IPv6 setup is conditional on `CONFIG_IPV6`.

## Integration Points
It integrates with `cxgb4` through `cxgb4_uld_info`, with the TLS stack through `tlsdev_ops`, with adapter stats through `adap->ch_ktls_stats`, and with Chelsio firmware through CPL and FW_ULPTX work requests. Active TIDs are indexed in the ULD context xarray so async CPL replies and detach cleanup can find TLS contexts.

## Risks
The code has complex lifetime edges around `pending_close`, completion timeouts, async open/TCB replies, module references, and xarray TID ownership. TX segmentation has many partial-record cases; incorrect offsets around TLS headers, IVs, tags, or AES block alignment can corrupt encrypted output. Descriptor credit handling, DMA mapping failures, and queue wraparound are also high-risk. Software fallback returns `NETDEV_TX_OK` after consuming/freeing skbs, so callers depend on exact ownership semantics.

## Test/Build Signals
Build coverage requires `CONFIG_CHELSIO_T4`, Chelsio crypto support, and kTLS device offload support. Useful runtime signals are successful ULD registration, `ktls_tx_connection_open/fail/close`, encrypted packet/byte counters, fallback counters, and absence of `incorrect tx_info/tid/atid` and `drop_no_sync_data` messages during TLS TX tests.
