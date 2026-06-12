# Research: sources/linux/drivers/net/ovpn/pktid.h

## Purpose
This header defines OpenVPN packet-id replay-window state and helpers for generating packet ids and constructing AEAD nonces.

## Important APIs/Data Structures
- `struct ovpn_pktid_xmit` holds an atomic transmit sequence number.
- `struct ovpn_pktid_recv` stores replay history bitmap, deque base/extent, expiry, highest id/time, id floor, max backtrack, and lock.
- `ovpn_pktid_xmit_next()` atomically returns the next non-zero packet id and errors when the 32-bit space wraps.
- `ovpn_pktid_aead_write()` writes a 12-byte AEAD IV from a 4-byte packet id plus 8-byte nonce tail.

## Control Flow
Transmit id allocation is a single atomic fetch-add-unless operation that refuses id zero. Nonce writing serializes the packet id in network byte order, then appends the nonce tail. Receive control flow is implemented in `pktid.c`.

## Dependencies
The header depends on `proto.h` for nonce-size constants and on Linux atomic, bitmap, spinlock, and endian helpers through included kernel headers.

## Integration Points
Crypto code uses packet ids as AEAD nonce input and uses receive state for anti-replay enforcement. Peer crypto state likely owns these structures per key direction.

## Risks
Packet id wrap is fatal for AEAD nonce uniqueness and correctly returns `-ERANGE`; callers must treat that as a rekey requirement. The inline nonce write assumes valid destination storage and matching nonce-tail size.

## Test/Build Signals
Build signals include `BUILD_BUG_ON()` enforcing nonce layout. Runtime tests should exercise transmit wrap behavior, nonce byte ordering, and the receive replay cases in `pktid.c`.
