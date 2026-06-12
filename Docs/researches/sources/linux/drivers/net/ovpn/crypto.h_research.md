# Research: sources/linux/drivers/net/ovpn/crypto.h

## Purpose
This header defines OpenVPN crypto configuration, key-slot, and crypto-state interfaces shared by netlink control paths and data-path encryption/decryption.

## Important APIs/Data Structures
`struct ovpn_key_direction` carries cipher key and nonce-tail pointers for one direction. `struct ovpn_key_config` contains cipher algorithm, key id, and encrypt/decrypt directions. `struct ovpn_peer_key_reset` packages a target slot and key config. `struct ovpn_crypto_key_slot` stores key id, AEAD transforms, nonce tails, packet ID TX/RX state, refcount, and RCU head. `struct ovpn_crypto_state` stores two RCU slots and the primary index.

## Control Flow
Inline helpers initialize a crypto state, get/put key-slot references, look up a slot by key id, and get the primary slot. Lookups run under RCU and take a kref before returning. Declarations expose reset, delete, release, swap, config-get, and kill-key operations implemented in `crypto.c`.

## Dependencies
The header depends on packet ID definitions, OpenVPN protocol constants, RCU, kref, spinlocks, and UAPI enums for cipher algorithms and key slots.

## Integration Points
`crypto.c`, `crypto_aead.c`, `io.c`, peer management, and netlink key handlers include this header. It is the contract that allows userspace key configuration to become data-path AEAD state.

## Risks
The inline key-id lookup must reset stale pointers when neither slot matches. Callers that receive a non-NULL slot own a kref and must call `ovpn_crypto_key_slot_put`. The primary index and slots are RCU/spinlock protected; direct access outside helpers can break rotation safety.

## Test/Build Signals
Build should verify all crypto users agree on struct definitions and constants. Runtime tests should cover empty state lookups, primary and secondary lookups, concurrent slot replacement, and balanced kref puts on all IO completion paths.
