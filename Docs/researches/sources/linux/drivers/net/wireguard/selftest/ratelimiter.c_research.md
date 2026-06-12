# Research: sources/linux/drivers/net/wireguard/selftest/ratelimiter.c

## Purpose
This DEBUG-only selftest validates the WireGuard handshake ratelimiter's token-bucket behavior for IPv4/IPv6 and namespace-aware source tracking.

## Important APIs/Data Structures
- `wg_ratelimiter_selftest()` is the exported test entry point.
- The tests synthesize SKBs/source addresses and call `wg_ratelimiter_allow()`.
- It exercises burst allowance, depletion, refill over time, garbage collection, and address-family handling.

## Control Flow
When DEBUG module initialization runs, the test initializes ratelimiter state, creates packet scenarios, checks allow/deny outcomes against expected token-bucket behavior, waits or advances timing where needed, and tears the ratelimiter down.

## Dependencies
It depends on the ratelimiter implementation, SKB construction/access helpers, networking namespace state, kernel timing delays, and DEBUG build inclusion.

## Integration Points
- Called from `main.c` in DEBUG builds.
- Covers the admission gate used by `receive.c` before expensive handshake processing.

## Risks
- Timing-sensitive tests can be fragile under slow or heavily loaded environments.
- Because the ratelimiter is global/reference-counted, selftest setup and cleanup must not disturb live device expectations.
- DEBUG-only coverage does not replace runtime flood testing.

## Test/Build Signals
- DEBUG module load fails if ratelimiter expectations fail.
- Useful runtime signals are correct initial bursts, subsequent throttling, refill after delay, and independent IPv4/IPv6 source buckets.
