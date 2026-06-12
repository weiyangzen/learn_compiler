# Research: sources/linux/io_uring/napi.c

## Purpose
This file implements optional NAPI busy-poll integration for io_uring when `CONFIG_NET_RX_BUSY_POLL` is enabled. It tracks NAPI IDs associated with socket requests and runs busy-poll loops during CQ waiting or SQPOLL polling.

## Important APIs/Data Structures
The core structure is `io_napi_entry`, containing a NAPI id, list/hash nodes, timeout, and RCU head. Exported APIs are `io_napi_init()`, `io_napi_free()`, `io_register_napi()`, `io_unregister_napi()`, `__io_napi_add_id()`, `__io_napi_busy_loop()`, and `io_napi_sqpoll_busy_poll()`.

## Control Flow
Initialization sets tracking inactive and busy-poll defaults from sysctl. Registration installs static or dynamic tracking settings, clears old entries, and caps busy-poll time. Dynamic tracking adds socket NAPI IDs as requests are seen; static mode allows explicit add/delete. Busy-loop execution iterates tracked NAPI IDs under RCU, stops on wake conditions, signals, work availability, or timeout, and removes stale dynamic entries.

## Dependencies
It depends on `io_uring.h`, `napi.h`, networking busy-poll APIs, RCU, spinlocks, hash/list helpers, jiffies, and `sysctl_net_busy_poll`.

## Integration Points
`io_ring_ctx_alloc()` calls `io_napi_init()` and teardown calls `io_napi_free()`. Wait paths call `io_napi_busy_loop()` through the header. SQPOLL can call `io_napi_sqpoll_busy_poll()`. Network request paths can call `io_napi_add()` inline from the header.

## Risks
RCU/list deletion must remain safe while busy loops iterate. Tracking mode changes race with dynamic additions, so `__io_napi_add_id()` verifies the expected mode under lock. Busy polling can waste CPU if timeout/prefer settings are wrong, and it is disabled for IOPOLL registration.

## Test/Build Signals
Build is gated by `CONFIG_NET_RX_BUSY_POLL`; otherwise stubs return unsupported/no-op. Runtime signals include register/unregister results, static add/delete validation, dynamic NAPI id aging, reduced wait latency under network receive load, SQPOLL busy-poll return value, and stale-entry cleanup.
