# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.h

## Purpose
This header defines the public cxgb4 Upper Layer Driver interface and several shared offload data structures. It is the contract between the base cxgb4 driver and ULD consumers.

## Important APIs/Data Structures
- Work request macros `INIT_TP_WR`, `INIT_TP_WR_CPL`, and `INIT_ULPTX_WR` initialize firmware WR headers.
- `struct tid_info` stores TID, server TID, active-open TID, filter TID, hash TID, and ETHOFLD EOTID tables plus locks and counters.
- Inline helpers look up/insert/free TIDs and EOTIDs.
- `struct filter_ctx` lets async filter operations signal completions to callers.
- `enum cxgb4_uld`, `enum cxgb4_tx_uld`, `enum cxgb4_state`, and `enum cxgb4_control` define ULD type and notification domains.
- `struct cxgb4_lld_info` is the adapter capability/resource bundle passed to ULD `add()` callbacks.
- `struct cxgb4_uld_info` is the callback table registered by a ULD.
- Prototypes expose ULD registration, offload send helpers, port/resource queries, MTU helpers, TPTE reads, timestamp reads, and BAR2 queue register lookup.

## Control Flow
The header provides inline state transitions for TID/EOTID accounting. Larger flows are implemented by C files: ULDs register a `cxgb4_uld_info`, the base driver calls `add()` with `cxgb4_lld_info`, then later invokes RX, state, control, and offload handlers as needed.

## Dependencies
It includes Linux cache, spinlock, skb, inetdevice, atomic, and TLS headers, plus `cxgb4.h`. Optional TLS and XFRM callback fields are compiled conditionally.

## Integration Points
This header is included by ULD modules and core cxgb4 files such as filtering, L2T, scheduler users, and TC offload code. `tid_info` is central to connection, filter, and ETHOFLD resource allocation across the driver.

## Risks
Because this is a broad shared ABI inside the kernel tree, structure layout or enum changes can break multiple ULDs. TID counters must match table mutations exactly. Inline helpers do not lock on their own, so callers must hold the appropriate lock or otherwise serialize access.

## Test/Build Signals
Build signals include all ULD modules compiling against the callback and resource structures. Runtime signals include correct TID/EOTID accounting, ULD attach state changes, offload send functionality, and optional TLS/XFRM ops appearing only when configured.
