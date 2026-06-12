# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.h

## Purpose
This header defines connection-management constants and helpers for CHTLS. It contains TCB bitfield helpers, TCP/TLS header size constants, deferred skb metadata, accept queue macros, request-socket initialization, wakeup helpers, and WR queue helpers.

## Important APIs/Data Structures
- TCB macros such as `TCB_ULP_TYPE_V()`, `TCB_ULP_RAW_V()`, `TF_TLS_*_V()`, and `TF_RX_QUIESCE_V()` describe hardware TCB fields used by CHTLS.
- `MAX_RCV_WND`, `MIN_RCV_WND`, `TX_HEADER_LEN`, `TX_TLSHDR_LEN`, and `TXDATA_SKB_LEN` define hardware and skb sizing constraints.
- `struct deferred_skb_cb` stores deferred handler state in `skb->cb`.
- `chtls_init_rsk_ops()` prepares CHTLS request-socket ops using the TCP slab.
- `enqueue_wr()` and `dequeue_wr()` maintain the per-socket work-request tracking list.

## Control Flow
Inline helpers are used throughout CHTLS connection management. Request-socket helpers initialize or free request sockets, skb helpers unlink/free queued receive buffers, and WR helpers track outstanding skbs until firmware ACKs return credits.

## Dependencies
The header depends on CHTLS structures from `chtls.h`, Linux TCP/request socket internals, Chelsio firmware/CPL structures, and `skb->cb` layout assumptions.

## Integration Points
`chtls_cm.c`, `chtls_io.c`, `chtls_hw.c`, and `chtls_main.c` use this header to share constants and helper routines. It links socket protocol operations, deferred CPL handling, and hardware work-request tracking.

## Risks
Macros encode hardware bit positions; a wrong mask or shift would program invalid TCB state. `enqueue_wr()` increments skb references, so dequeue/free symmetry is essential. `chtls_reqsk_free()` assumes `rsk_listener` ownership and the request-socket slab are valid.

## Test/Build Signals
Compile coverage should validate that all referenced CPL and TCP structures are visible. Runtime signals include correct WR list drain on FW ACKs, no request-socket leaks during listen/abort tests, and stable receive-window behavior under large reads.
