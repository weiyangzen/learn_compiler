# Research: sources/linux/drivers/s390/crypto/zcrypt_ep11misc.c

## Purpose
This file implements EP11 helper operations for zcrypt and pkey. It validates EP11 key blobs, builds EP11 CPRBs and ASN.1-like payloads, queries card/domain information, generates AES key blobs, imports clear keys through wrap/unwrap flows, derives protected keys, and selects EP11 APQNs by hardware, API, and wrapping-key criteria.

## Important APIs/Data Structures
Exported APIs include `ep11_kb_wkvp()`, `ep11_check_aes_key_with_hdr()`, `ep11_check_ecc_key_with_hdr()`, `ep11_check_aes_key()`, `ep11_get_card_info()`, `ep11_get_domain_info()`, `ep11_genaeskey()`, `ep11_clr2keyblob()`, `ep11_kblob2protkey()`, and `ep11_findcard2()`. Internal helpers include `ep11_kb_split()`, `ep11_kb_decode()`, `alloc_cprbmem()`, `asn1tag_write()`, `prep_head()`, `prep_urb()`, `check_reply_pl()`, `check_reply_cprb()`, `_ep11_genaeskey()`, `ep11_cryptsingle()`, `_ep11_unwrapkey()`, and `_ep11_wrapkey()`. The file maintains an 8 KiB CPRB mempool and a mutex-protected status array.

## Control Flow
Key validation decodes optional EP11 headers, checks token type/version/length, verifies `EP11_STRUCT_MAGIC`, and optionally requires `EP11_BLOB_PKEY_EXTRACTABLE`. EP11 request functions allocate CPRB payload buffers, write a payload header with API ordinal and function ID, encode arguments as tags, prepare an `ep11_urb`, call `zcrypt_send_ep11_cprb()`, validate CPRB and payload return status, then copy returned data. Clear-key import generates a temporary KEK, encrypts the clear key with `ep11_cryptsingle()`, then unwraps the encrypted value into the requested key blob. Protected-key derivation wraps an EP11 key using CPACF wrap and parses the returned info block.

## Dependencies
The implementation depends on Linux mempools, random/slab helpers, AES block size, `asm/zcrypt.h`, `asm/pkey.h`, AP bus APIs, zcrypt API/debug headers, message type 6 URB send support, and CCA token constants from `zcrypt_ccamisc.h`.

## Integration Points
The helper functions are called by pkey/zcrypt code and CEX4 sysfs paths. All hardware communication uses `zcrypt_send_ep11_cprb()`. APQN discovery integrates with `zcrypt_device_status_mask_ext()` and optional `ep11_get_card_info()`/`ep11_get_domain_info()` probes.

## Risks
Payload construction is highly layout-sensitive and uses length encodings limited to 16-bit sizes. Secure-key buffers require scrubbing on failure and success paths. `ep11_kblob2protkey()` temporarily zeroes the overlayed old-style header, so the caller must treat the input blob as modified in that path. SE guest handling changes required API ordinal and pinblob shape.

## Test/Build Signals
Exports indicate cross-module use. Build depends on EP11 CPRB/URB definitions and pkey blob headers. Runtime tests require EP11-capable APQNs, including cases for headered AES, old-style AES, ECC blobs, API filtering, clear-key import, and protected-key extraction.
