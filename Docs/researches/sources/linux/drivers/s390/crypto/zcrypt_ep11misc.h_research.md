# Research: sources/linux/drivers/s390/crypto/zcrypt_ep11misc.h

## Purpose
This header defines the public EP11 helper interface and EP11 key-blob structures used by zcrypt and pkey code.

## Important APIs/Data Structures
It defines EP11 API ordinal constants `EP11_API_V1`, `EP11_API_V4`, and `EP11_API_V6`, blob magic `EP11_STRUCT_MAGIC`, extractability bit `EP11_BLOB_PKEY_EXTRACTABLE`, and token versions `TOKVER_EP11_AES`, `TOKVER_EP11_AES_WITH_HEADER`, and `TOKVER_EP11_ECC_WITH_HEADER`. `struct ep11keyblob` models the EP11 secure key payload, including wrapping-key verification pattern, attributes, mode, IV, encrypted key data, and MAC. `struct ep11_card_info` and `struct ep11_domain_info` carry query results. The header declares validation, query, generation, clear-key import, APQN selection, protected-key derivation, and lifecycle functions.

## Control Flow
The only inline flow is `is_ep11_keyblob()`, which casts a byte buffer to `struct ep11keyblob` and checks the magic/version field. Other functions are declarations implemented in `zcrypt_ep11misc.c`.

## Dependencies
It includes `asm/zcrypt.h` and `asm/pkey.h`, relying on EP11 URB, pkey header, and key type definitions from the s390 interfaces.

## Integration Points
This header is consumed by EP11 helper implementation and CEX4 driver code that exposes EP11 card/domain sysfs attributes. It is also the contract for callers that generate or translate EP11 key blobs.

## Risks
`is_ep11_keyblob()` assumes the caller supplied at least enough bytes for the accessed field; callers must length-check before using it on untrusted buffers. Packed binary structure definitions must remain aligned with firmware and pkey ABI expectations.

## Test/Build Signals
Compilation checks token constants and structures against kernel pkey/zcrypt headers. Runtime validation should exercise both headered and old-style EP11 AES blobs, ECC blobs, and APQN filtering by API and WKVP.
