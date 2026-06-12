# Research: sources/linux/net/mac802154/llsec.c

## Purpose
`llsec.c` implements mac802154 low-level IEEE 802.15.4 security: security parameter storage, key/device/security-level tables, AES-CCM/CTR transform setup, outgoing encryption, incoming decryption, and frame-counter replay protection.

## Important APIs/Data Structures
- Public entry points: `mac802154_llsec_init()`, `mac802154_llsec_destroy()`, `mac802154_llsec_get_params()`, `mac802154_llsec_set_params()`, table add/delete helpers, `mac802154_llsec_encrypt()`, and `mac802154_llsec_decrypt()`.
- `struct mac802154_llsec_key` wraps an `ieee802154_llsec_key`, three `ccm(aes)` AEAD transforms for 4/8/16 byte MICs, a `ctr(aes)` transform for ENC-only security, and a `kref`.
- `struct mac802154_llsec_device` is indexed by short/PAN and extended address hash tables and contains a spinlock-protected frame counter/key list.
- Security-level entries describe allowed security levels per frame type and command frame.

## Control Flow
- Initialization clears state, sets the default key source to all `0xff`, initializes lists/hash tables, and prepares the rwlock.
- Key add deduplicates by key id and shared AES material, allocates crypto transforms, then publishes the key entry with RCU list insertion.
- Device add validates duplicate short/long identities, initializes per-device locks and key lists, and indexes the device in RCU hash tables.
- Encrypt pulls/parses the 802.15.4 header, skips unsecured frames, checks MTU room for MIC/FCS, looks up the key, atomically advances the local frame counter, pushes the header back, then encrypts/MICs the payload.
- Decrypt peeks the header, rejects disabled or unsupported security, looks up key/device/security-level policy, checks replay counters, updates device key tracking, and decrypts or authenticates in place.

## Dependencies
- Uses Linux crypto APIs: `crypto_alloc_aead("ccm(aes)")`, `crypto_alloc_sync_skcipher("ctr(aes)")`, scatterlists, AEAD requests, and skcipher requests.
- Uses RCU lists/hash tables, `kref`, rwlocks, spinlocks, skb header helpers, and 802.15.4 header/security helpers from the IEEE 802.15.4 stack.
- Includes `ieee802154_i.h` and `llsec.h`.

## Integration Points
- Called from `tx.c` before normal data transmit and from `rx.c` before delivery to netdev/MAC command handlers.
- Exposed through `mib.c` wrappers and `mac_cmd.c` LLSEC ops for cfg802154/MLME users.
- Consumes local PAN, hwaddr, coordinator, key, device, and security-level state configured by upper layers.

## Risks
- Correct lock pairing is critical: public table mutation is serialized externally by `sec_mtx`, while readers rely on RCU plus `sec->lock` only for params.
- Frame-counter handling rejects overflow and stale counters; off-by-one or endian mistakes would break interoperability or replay protection.
- AEAD auth length selection assumes only 4/8/16 byte MIC sizes; unexpected levels hit `BUG()`.
- The decrypt security-level test is subtle and policy-sensitive, especially around `device_override` and level 0 exemptions.

## Test/Build Signals
- Build requires crypto AEAD/skcipher support and the mac802154 module objects using this file.
- No local tests live in this file; behavior is indirectly exercised by 802.15.4 TX/RX paths and any cfg802154 LLSEC users.
- Compile-time signals include `BUILD_BUG_ON()` checks for auth-size array coverage and address-size assumptions.
