# Research: sources/linux/drivers/net/wireguard/ratelimiter.h

## Purpose
This header declares WireGuard's handshake ratelimiter lifecycle and packet admission API.

## Important APIs/Data Structures
- `wg_ratelimiter_init()` and `wg_ratelimiter_uninit()` manage global ratelimiter state.
- `wg_ratelimiter_allow(struct sk_buff *skb, struct net *net)` returns whether an incoming packet may proceed.
- `wg_ratelimiter_selftest()` is available in DEBUG builds.

## Control Flow
The header has no runtime flow. Device lifecycle code initializes/uninitializes the ratelimiter, while receive handshake paths call `wg_ratelimiter_allow()` on candidate packets.

## Dependencies
It forward-declares `struct sk_buff` and `struct net`, keeping the interface small.

## Integration Points
- Included by `device.c`, `main.c`, `receive.c`, and the ratelimiter selftest.
- Constants governing behavior come from `messages.h` in the implementation.

## Risks
- The init/uninit API hides global reference counting; callers must pair calls correctly.
- Packet admission is security-sensitive because it protects the Noise handshake path from CPU exhaustion.

## Test/Build Signals
- DEBUG builds expose and run the selftest.
- Normal runtime testing should include allowed/rejected handshake traffic and module/device teardown.
