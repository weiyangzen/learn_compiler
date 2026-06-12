# Research: sources/linux/include/net/busy_poll.h

## Purpose

This header defines network busy-poll support helpers. It connects sockets and skbs to NAPI IDs, exposes busy-loop entry points, and provides configuration-dependent inline behavior for low-latency polling.

## Important APIs/data structures

- `MIN_NAPI_ID` reserves low integer values for unset/sender CPU markers and defines the first valid NAPI ID.
- `napi_id_valid()` validates NAPI IDs against `MIN_NAPI_ID`.
- `BUSY_POLL_BUDGET` is the default per-loop budget.
- With `CONFIG_NET_RX_BUSY_POLL`, `sysctl_net_busy_read` and `sysctl_net_busy_poll` hold global busy-poll tunables, and `napi_busy_loop()`, `napi_busy_loop_rcu()`, `napi_suspend_irqs()`, and `napi_resume_irqs()` are available.
- `net_busy_loop_on()`, `sk_can_busy_loop()`, `busy_loop_current_time()`, `busy_loop_timeout()`, `sk_busy_loop_timeout()`, and `sk_busy_loop()` implement the inline policy checks around busy polling.
- `__skb_mark_napi_id()`, `skb_mark_napi_id()`, `sk_mark_napi_id()`, `sk_mark_napi_id_set()`, `__sk_mark_napi_id_once()`, and `sk_mark_napi_id_once()` propagate NAPI identity from receive paths to sockets.

## Control flow

NIC receive paths mark skbs with a cached NAPI ID. Protocol handlers then copy the skb NAPI ID to the socket using `sk_mark_napi_id()` or setup variants. When a socket operation is allowed to busy loop, `sk_busy_loop()` reads the socket NAPI ID, preference, and budget, then invokes `napi_busy_loop()` until the loop-end predicate or timeout says to stop. Poll/select-style callers use `busy_loop_timeout()`, while socket-specific paths use `sk_busy_loop_timeout()`.

## Dependencies

The header includes netdevice, scheduler clock/signal, IP, and XDP headers. It relies on `struct sock`, `struct sk_buff`, `struct napi_struct`, `struct gro_node`, `current`, `signal_pending()`, `READ_ONCE()`, `WRITE_ONCE()`, `time_after()`, and socket RX queue helpers. Behavior changes substantially under `CONFIG_NET_RX_BUSY_POLL`.

## Integration points

Drivers and GRO receive paths use skb marking helpers. Protocol receive handlers use socket marking helpers to make future reads aware of the NAPI source. Socket polling and receive paths use `sk_can_busy_loop()` and `sk_busy_loop()` to reduce latency when configured. Sysctl integration supplies global busy-poll time limits.

## Risks

NAPI ID validity is subtle because low values are reserved and should not be treated as pollable IDs. Busy polling can waste CPU or affect latency if timeout calculations or budgets are wrong. `sk_can_busy_loop()` checks pending signals; bypassing that policy could harm responsiveness. The disabled-configuration stubs return immediate timeout/no busy loop, so callers must tolerate no-op behavior.

## Test/build signals

Builds should cover `CONFIG_NET_RX_BUSY_POLL=y` and disabled configurations. Tests should validate NAPI ID propagation from skb to socket, timeout behavior against sysctl and socket `sk_ll_usec`, default budget fallback, nonblocking behavior, signal-pending exit, and no-op behavior when busy poll support is disabled.
