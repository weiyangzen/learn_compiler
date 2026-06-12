# Research: sources/linux/drivers/net/wireguard/noise.c

## Purpose
This file implements WireGuard's NoiseIK handshake and session key lifecycle: static identity handling, handshake message creation/consumption, key derivation, replay/keypair management, and cryptographic helper functions.

## Important APIs/Data Structures
- `wg_noise_init()` prepares protocol constants.
- `wg_noise_handshake_init()`, `wg_noise_handshake_clear()`, and `wg_noise_precompute_static_static()` manage per-peer handshake state.
- `wg_noise_set_static_identity_private_key()` updates the device static keypair.
- `wg_noise_handshake_create_initiation()` / `consume_initiation()` and `create_response()` / `consume_response()` implement the handshake exchange.
- `wg_noise_handshake_begin_session()` derives and installs transport keypairs.
- `wg_noise_keypair_get()`, `wg_noise_keypair_put()`, `wg_noise_keypairs_clear()`, `wg_noise_received_with_keypair()`, and `wg_noise_expire_current_peer_keypairs()` manage keypair refcounts and rotation.
- Internal helpers implement chaining-key/hash mixing, HKDF/HMAC/BLAKE2s, AEAD, timestamp generation, and keypair allocation/freeing.

## Control Flow
Handshake creation locks the peer handshake, mixes static/ephemeral DH values, encrypts payload fields, assigns sender indexes, and sets the handshake state. Consumption validates MAC/cookie gates elsewhere, locates peers by static key or index, checks timestamps/replay state, updates endpoint-independent handshake state, and returns the peer for response/session work. Beginning a session derives sending/receiving keys based on initiator/responder role, inserts a keypair into the index table, and rotates `current`, `previous`, and `next` keypair slots under a spinlock.

## Dependencies
It depends on WireGuard messages, peer lookup, peer/device state, and timers. It uses kernel Curve25519, ChaCha20-Poly1305, BLAKE2s/HMAC-style primitives, random bytes, RCU, rwsems, spinlocks, krefs, and time APIs.

## Integration Points
- Send/receive handshake paths call create/consume/begin-session functions.
- Peer creation initializes handshakes and precomputed static-static secrets.
- Netlink private-key changes recompute static identity and expire active keypairs.
- Peer lookup tables map sender/receiver indexes and public keys to peers.

## Risks
- This is security-critical code: nonce/counter, key erasure, timestamp replay, constant-time comparison, and keypair rotation bugs can break confidentiality or authentication.
- Locking is layered between handshake rwsem, keypair spinlock, RCU, and kref release; mistakes can cause races or stale key use.
- Memory must be explicitly zeroed for secrets and ephemeral state.
- Protocol constants and message layout must remain interoperable with other WireGuard implementations.

## Test/Build Signals
- Build checks crypto API availability and protocol struct sizes through users.
- Behavioral signals are successful handshakes, rekeys, replay rejection, session rotation, and interop with userspace WireGuard.
- DEBUG module selftests do not directly exhaustively test this file, so integration/interop testing is important.
