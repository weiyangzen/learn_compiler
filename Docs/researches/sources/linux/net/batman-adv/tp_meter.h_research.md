# Research: sources/linux/net/batman-adv/tp_meter.h

## Purpose

`tp_meter.h` declares the throughput-meter interface used by mesh setup, userspace control paths, receive routing, and teardown code. It keeps the ICMP throughput-test implementation hidden behind a small API.

## Important APIs/data structures

The header exposes `batadv_tp_meter_init()` for global initialization, `batadv_tp_start()` to begin a test toward a destination MAC and return a cookie, `batadv_tp_stop()` to stop a test toward a destination with a reason value, `batadv_tp_stop_all()` to terminate all sessions for a mesh interface, and `batadv_tp_meter_recv()` to process a received TP skb.

The API uses `struct batadv_priv`, `struct sk_buff`, byte MAC addresses, `u32` test lengths and cookies, and `u8` return values. The private per-session structures are intentionally not exposed by this header.

## Control flow

Initialization code calls `batadv_tp_meter_init()` once to fill global random payload state. Control paths call `batadv_tp_start()` and receive a session cookie immediately while the implementation runs the test asynchronously. Stop paths call `batadv_tp_stop()` for one peer or `batadv_tp_stop_all()` during teardown. Receive routing passes ICMP TP packets into `batadv_tp_meter_recv()`, which consumes the skb.

## Dependencies

The header depends on `main.h`, Linux skb definitions, and fixed-width kernel types. Its implementation depends on `tp_meter.c`; callers also indirectly depend on ICMP TP packet definitions from batman-adv packet headers through the receive path.

## Integration points

`routing.c` uses `batadv_tp_meter_recv()` for `BATADV_TP` ICMP packets. Netlink/control code uses the start/stop functions. Mesh lifecycle code uses `batadv_tp_stop_all()` to ensure no kthreads, timers, or receiver sessions survive after the mesh is deactivated.

## Risks

The header does not encode skb ownership in types; callers must know that `batadv_tp_meter_recv()` consumes the skb. The stop reason is an untyped `u8`, so callers must pass values aligned with the throughput-meter reason enum used by the implementation. Starting a session with a zero test length is valid and means the implementation default is used.

## Test/build signals

Compile signals include all callers agreeing on function signatures and the init function being used in an `__init` context by the implementation. Behavioral signals include successful start cookie reporting, one-session-per-peer enforcement, received TP dispatch from routing, and full cleanup on `batadv_tp_stop_all()`.
