# Research: sources/linux/drivers/net/wireguard/noise.h

## Purpose
This header defines WireGuard Noise handshake/keypair state and exposes the cryptographic session-management API used by peers, send/receive paths, netlink, and device teardown.

## Important APIs/Data Structures
- `struct noise_replay_counter` stores the sliding replay window.
- `struct noise_symmetric_key`, `struct noise_keypair`, and `struct noise_keypairs` represent active transport keys and rotation slots.
- `struct noise_static_identity` stores the device static keypair and identity lock.
- `enum noise_handshake_state` and `struct noise_handshake` represent per-peer handshake progress and transcript material.
- Public functions cover initialization, handshake clear/init, keypair get/put/clear, key expiry, static key setting, precomputation, handshake message create/consume, and session derivation.

## Control Flow
The header provides the state machine contract: peers move through zeroed, initiation created/consumed, response created/consumed, then session-derived states. `wg_noise_reset_last_sent_handshake()` initializes timing so a peer can immediately initiate when needed.

## Dependencies
It includes WireGuard message constants and peer lookup structures, plus Linux spinlock, atomic, rwsem, mutex, and kref primitives.

## Integration Points
- Embedded in `struct wg_device` for static identity and `struct wg_peer` for handshake/keypairs.
- Called by send/receive paths for handshake and data key management.
- Called by netlink/device/timers when keys change, peers stop, or sessions expire.

## Risks
- Struct layout encodes concurrency expectations: some fields are immutable after init, others require the handshake rwsem or keypair spinlock.
- Replay-window constants are sourced from `messages.h`; mismatches with receive validation break packet acceptance.
- Any API change here has broad security and lifecycle impact across WireGuard.

## Test/Build Signals
- Compile coverage is broad because most WireGuard files include this header directly or indirectly.
- Runtime signals include handshakes, rekeys, stale-key rejection, replay rejection, and peer removal without leaks.
