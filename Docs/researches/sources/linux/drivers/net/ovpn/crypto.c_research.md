# Research: sources/linux/drivers/net/ovpn/crypto.c

## Purpose
This file manages OpenVPN per-peer crypto key slots. It installs, deletes, swaps, looks up, and releases primary and secondary AEAD key slots under RCU so data-path encryption and decryption can run concurrently with key rotation.

## Important APIs/Data Structures
Public APIs include `ovpn_crypto_state_reset`, `ovpn_crypto_key_slot_delete`, `ovpn_crypto_key_slots_swap`, `ovpn_crypto_config_get`, `ovpn_crypto_kill_key`, `ovpn_crypto_state_release`, and `ovpn_crypto_key_slot_release`. `struct ovpn_crypto_state` owns two RCU key-slot pointers, a primary index, and a spinlock. `struct ovpn_crypto_key_slot` holds AEAD transforms, nonce tails, packet ID state, a kref, and RCU head.

## Control Flow
Reset validates the requested slot, creates a new AEAD key slot, replaces the current primary or secondary pointer under the crypto-state spinlock, and drops the old slot reference. Delete similarly replaces one slot with NULL and puts the removed key. Swap changes only `primary_idx`, making the old secondary primary atomically for readers. Config-get reads the selected slot under RCU and returns non-secret algorithm and key-id data. Kill-key removes the slot with a matching key id and reports whether removal happened. Key-slot release defers AEAD destruction through RCU.

## Dependencies
The implementation depends on AEAD key-slot creation/destruction from `crypto_aead.c`, packet ID state, RCU, kref, spinlocks, OpenVPN UAPI key slot values, and peer lifetime rules.

## Integration Points
Netlink key commands call reset, delete, swap, get, and kill helpers. `io.c` looks up primary keys for TX and key-id-matching slots for RX. Peer teardown calls `ovpn_crypto_state_release` after references are gone.

## Risks
`ovpn_crypto_kill_key` assumes slot pointers are non-NULL before dereferencing key ids; callers need initialized state and should avoid invoking it when both slots are empty. RCU readers must hold references with `kref_get_unless_zero`. Swap does not validate that a secondary key exists, so userspace sequencing matters. Secret key material is not returned by config-get.

## Test/Build Signals
Tests should install primary and secondary keys, swap them, query metadata, delete each slot, kill keys by id, rotate while packets are in flight, and verify RCU-delayed key destruction does not race data-path callbacks.
