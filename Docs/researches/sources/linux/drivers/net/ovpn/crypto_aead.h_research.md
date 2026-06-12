# Research: sources/linux/drivers/net/ovpn/crypto_aead.h

## Purpose
This header declares the OpenVPN AEAD crypto interface used by key management and IO code.

## Important APIs/Data Structures
It declares `ovpn_aead_encrypt`, `ovpn_aead_decrypt`, `ovpn_aead_crypto_key_slot_new`, `ovpn_aead_crypto_key_slot_destroy`, and `ovpn_aead_crypto_alg`. The functions operate on `struct ovpn_peer`, `struct ovpn_crypto_key_slot`, `struct ovpn_key_config`, and skbuffs.

## Control Flow
The header has no runtime flow. Callers create key slots from key configs, pass slots to encrypt/decrypt for packet processing, query the algorithm for reporting, and destroy slots after RCU/kref lifetime ends.

## Dependencies
It includes `crypto.h`, basic integer types, and skbuff declarations. Implementations depend on crypto and OpenVPN protocol helpers.

## Integration Points
`crypto.c` uses this interface for key-slot lifecycle and config reporting. `io.c` uses encrypt/decrypt functions in data-path callbacks.

## Risks
The API transfers neither peer nor key references by itself; callers must hold references until completion callbacks put them. Misusing destroy before RCU grace periods would race async crypto users.

## Test/Build Signals
Build tests should ensure all declarations match `crypto_aead.c`. Runtime validation belongs to encrypt/decrypt and key management tests that include this header.
