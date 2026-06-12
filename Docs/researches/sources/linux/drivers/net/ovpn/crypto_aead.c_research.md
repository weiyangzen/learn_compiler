# Research: sources/linux/drivers/net/ovpn/crypto_aead.c

## Purpose
This file implements OpenVPN AEAD packet encryption and decryption. It builds OpenVPN DATA_V2 headers, nonces, scatterlists, async AEAD requests, key slots, and algorithm mapping for AES-GCM and ChaCha20-Poly1305.

## Important APIs/Data Structures
Public APIs are `ovpn_aead_encrypt`, `ovpn_aead_decrypt`, `ovpn_aead_crypto_key_slot_new`, `ovpn_aead_crypto_key_slot_destroy`, and `ovpn_aead_crypto_alg`. Temporary request layout helpers calculate aligned storage for IV, `struct aead_request`, and scatterlists. `struct ovpn_crypto_key_slot` provides encrypt/decrypt transforms, nonce tails, key id, and packet ID state.

## Control Flow
Encryption ensures headroom and writable skb data, allocates temporary crypto storage, maps skb payload to scatterlist, reserves tag space, obtains the next packet id, builds nonce and OpenVPN opcode/key-id header, sets associated data, and calls `crypto_aead_encrypt` with `ovpn_encrypt_post` as callback. Decryption validates packet size, pulls the AEAD header/tag area, maps payload and tag, reconstructs IV from wire nonce and receive nonce tail, sets associated data, and calls `crypto_aead_decrypt` with `ovpn_decrypt_post`.

Key-slot creation validates the cipher algorithm and nonce-tail sizes, allocates the slot, creates encrypt and decrypt AEAD transforms, sets keys and auth size, validates IV size, copies nonce tails, and initializes packet-id state. Destroy frees both transforms and the slot.

## Dependencies
The file depends on the kernel crypto AEAD API, skbuff scatterlist mapping, OpenVPN protocol and packet-id helpers, async IO callbacks from `io.c`, peer state, and UAPI cipher enums.

## Integration Points
`crypto.c` uses key-slot creation/destruction for netlink key management. `io.c` invokes encrypt/decrypt and receives completion callbacks. The packet format must match OpenVPN userspace and peer implementations.

## Risks
Several error paths after temporary allocation return without freeing `crypto_tmp` unless completion cleanup is reached; callers depend on the paired callback flow and should audit direct returns carefully. Nonce exhaustion returns `-ERANGE` and causes key kill in the TX callback. Scatterlist sizing is bounded by `MAX_SKB_FRAGS + 2`. Any change to header, AAD, tag, or nonce layout breaks wire compatibility.

## Test/Build Signals
Tests should create AES-GCM and ChaCha20-Poly1305 key slots, reject unsupported algorithms and bad nonce-tail sizes, encrypt/decrypt fragmented and linear skbs, verify packet-id replay handling through RX callback, exercise async `-EINPROGRESS`, and force packet-id exhaustion/key-kill behavior.
