# Research: sources/linux/drivers/net/wireguard/peerlookup.c

## Purpose
This file implements WireGuard peer lookup tables: one keyed by peer public key and one keyed by transient handshake/keypair indexes.

## Important APIs/Data Structures
- `wg_pubkey_hashtable_alloc()`, `add()`, `remove()`, and `lookup()` manage the public-key hashtable protected by a mutex.
- `wg_index_hashtable_alloc()`, `insert()`, `replace()`, `remove()`, and `lookup()` manage index entries protected by a spinlock.
- Index entries carry a type mask distinguishing handshake indexes from keypair indexes.

## Control Flow
Public-key lookup hashes the 32-byte key with a per-table siphash key and returns a referenced peer if it is not dead. Index insertion generates random indexes until an unused bucket slot is found, then publishes the entry. Replacement swaps an old index entry for a new one when session keypairs are promoted. Lookup validates type mask and returns both the index entry and a referenced peer.

## Dependencies
It depends on peer definitions, WireGuard message key sizes, Linux hashtable helpers, siphash, random number generation, spinlocks, mutexes, and RCU/list primitives.

## Integration Points
- Peer creation/removal publishes and withdraws public-key entries.
- Noise handshake and keypair setup insert/replace/remove index entries.
- Receive path resolves handshake responses and data packets by sender/receiver index.
- Netlink uses public-key lookup to find configured peers.

## Risks
- Lookup must avoid resurrecting dead peers; reference acquisition must be conditional.
- Index collision handling must not loop indefinitely under extreme table pressure.
- Replacing/removing index entries while receive workers are active requires correct locking and RCU/refcount usage.

## Test/Build Signals
- Build checks compatibility with `struct wg_peer` and `struct noise_keypair` embedded entries.
- Runtime signals include handshakes, rekeys, peer removal during traffic, and data packet index lookup.
