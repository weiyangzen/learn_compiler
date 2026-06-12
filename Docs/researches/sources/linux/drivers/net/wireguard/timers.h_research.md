# Research: sources/linux/drivers/net/wireguard/timers.h

## Purpose
This header declares WireGuard peer timer lifecycle and event notification APIs, plus a helper for testing key/timer age expiration.

## Important APIs/Data Structures
- `wg_timers_init()` and `wg_timers_stop()` manage per-peer timer setup/teardown.
- Event functions notify timer logic about data sent/received, authenticated packets, handshakes, sessions, and traversal.
- `wg_birthdate_has_expired()` compares a nanosecond birthdate against a seconds-based lifetime using boottime.

## Control Flow
The inline expiration helper is used by send/receive/key management logic to decide whether key material is too old. Other declarations are implemented in `timers.c` and called by packet paths.

## Dependencies
It forward-declares `struct wg_peer` and includes Linux timekeeping, jiffies, and kernel helpers.

## Integration Points
- Included by peer, device, send, receive, and Noise/session code.
- Timing constants originate in `messages.h` users and are enforced by the implementation.

## Risks
- Expiration checks use coarse boottime in nanoseconds; callers must pass matching units.
- Timer event API names are similar but semantically distinct, so incorrect calls can alter keepalive/rekey behavior.

## Test/Build Signals
- Compile coverage checks declarations against timer implementation.
- Runtime signals include rekey timing, keepalive timing, and timer cleanup during peer/device removal.
