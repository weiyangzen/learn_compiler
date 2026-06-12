# Research: sources/linux/io_uring/napi.h

## Purpose
This header exposes io_uring NAPI busy-poll hooks and provides no-op stubs when busy-poll support is not configured.

## Important APIs/Data Structures
When enabled, it declares initialization/free, register/unregister, NAPI id add, blocking busy loop, and SQPOLL busy-poll functions. Inline helpers include `io_napi()`, `io_napi_busy_loop()`, and `io_napi_add()`. When disabled, equivalent inline stubs return false, zero, or `-EOPNOTSUPP`.

## Control Flow
Network paths can call `io_napi_add(req)` to record a socket's NAPI id in dynamic mode. Wait paths call `io_napi_busy_loop(ctx, iowq)` only when the list is non-empty. Register/unregister paths configure tracking mode and timeout.

## Dependencies
The enabled branch depends on `linux/io_uring.h`, `net/busy_poll.h`, socket lookup, and `io_wait_queue`. It assumes `io_ring_ctx` carries NAPI list, mode, timeout, and preference fields.

## Integration Points
It connects wait code, SQPOLL code, registration code, and network operation code to `napi.c`.

## Risks
Stub behavior must match callers' expectations on non-NAPI builds. `io_napi_add()` assumes `req->file` is a socket-like file when dynamic mode is active, so it defensively checks `sock` and `sock->sk`.

## Test/Build Signals
Build matrix should cover both `CONFIG_NET_RX_BUSY_POLL=y` and disabled configurations. Runtime signals are `-EOPNOTSUPP` stubs when disabled and NAPI register/add/busy-loop behavior when enabled.
