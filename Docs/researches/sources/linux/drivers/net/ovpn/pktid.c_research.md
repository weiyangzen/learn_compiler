# Research: sources/linux/drivers/net/ovpn/pktid.c

## Purpose
This file implements packet-id initialization and receive-side replay protection for OpenVPN AEAD packet ids.

## Important APIs/Data Structures
- `ovpn_pktid_xmit_init()` starts transmit sequence numbers at 1.
- `ovpn_pktid_recv_init()` clears receiver replay state and initializes its spinlock.
- `ovpn_pktid_recv()` validates packet id/time pairs against a sliding replay window.

## Control Flow
Receive validation rejects packet id zero, locks the replay state, expires old backtrack allowances, handles timestamp advancement or rollback, accepts in-order ids, accepts forward jumps while clearing skipped history bits, and accepts limited backtracks only if the id is above the floor and has not already been seen. Accepted packets refresh the expiry deadline.

## Dependencies
It depends on atomic operations, jiffies, spinlocks, and the replay-window definitions from `pktid.h`. It also includes ovpn private headers for module context.

## Integration Points
Crypto receive paths use this logic to reject duplicated or stale encrypted packets before delivering payloads. Transmit-side initialization pairs with `ovpn_pktid_xmit_next()` in the header, which supplies nonce packet ids.

## Risks
Replay-window arithmetic and timestamp comparisons are correctness-sensitive. Off-by-one bugs could either drop valid reordered packets or accept duplicates. The id-floor expiry policy depends on jiffies and must be robust across timer wrap semantics.

## Test/Build Signals
Useful tests include zero-id rejection, monotonic sequences, forward jumps smaller and larger than the replay window, duplicate backtrack rejection, old timestamp rejection, timestamp advancement reset, and expiry-driven id-floor updates.
