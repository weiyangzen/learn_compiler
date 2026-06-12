# Research: sources/linux/drivers/net/wireguard/peerlookup.h

## Purpose
This header declares WireGuard's public-key and index lookup table structures and APIs.

## Important APIs/Data Structures
- `struct pubkey_hashtable` wraps a fixed-size hashtable, siphash key, and mutex.
- `struct index_hashtable` wraps a fixed-size hashtable and spinlock.
- `enum index_hashtable_type` separates handshake and keypair entries.
- `struct index_hashtable_entry` embeds peer pointer, hlist node, type, and little-endian index.
- Allocation, add/remove, replace, and lookup APIs are declared for both table types.

## Control Flow
The header has no runtime flow, but its entry structs are embedded into peer handshake/keypair objects so lookup tables can map protocol indexes back to peers.

## Dependencies
It includes message constants, Linux hashtable, mutex, and siphash definitions.

## Integration Points
- Included by `noise.h`, `peerlookup.c`, and users that need index/public-key lookup contracts.
- Public-key table supports netlink peer configuration and handshake initiation lookup.
- Index table supports packet receive and session rotation.

## Risks
- The fixed bucket sizes are implementation choices; changing them affects memory/performance but not ABI.
- Entries store raw peer pointers, so lifetime protection must be supplied by lookup/refcount implementation.
- Type masks must remain consistent with how Noise inserts handshake vs keypair entries.

## Test/Build Signals
- Compile errors catch struct member/API drift.
- Runtime handshakes and encrypted data receive exercise both tables.
