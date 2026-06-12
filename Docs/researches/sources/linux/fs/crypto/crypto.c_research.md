# Research: sources/linux/fs/crypto/crypto.c

## Purpose
This file provides fscrypt core data-unit encryption/decryption helpers, bounce-page pool management, decrypt workqueue initialization, IV generation, and ratelimited fscrypt logging.

## Important APIs/Data Structures
- `fscrypt_read_workqueue` runs read decryption work.
- `fscrypt_bounce_page_pool` supplies ciphertext pages for writeback and zeroout.
- `fscrypt_inode_info_cachep` caches per-inode fscrypt state.
- `fscrypt_generate_iv()` implements policy-dependent IV construction.
- `fscrypt_crypt_data_unit()` performs one skcipher encrypt/decrypt operation.

## Control Flow
`fscrypt_init()` allocates a high-priority unbound read workqueue, creates the inode-info slab cache, and initializes the keyring at late init. `fscrypt_initialize()` lazily creates the bounce-page pool only for filesystems whose fscrypt operations require bounce pages.

Encryption and decryption helpers compute data-unit indices from folio/page offsets, validate alignment, generate IVs, and call `crypto_skcipher_encrypt()` or decrypt. Pagecache encryption allocates a bounce page, encrypts one or more data units into it, and links it back to the source folio through page private data. In-place block helpers reject filesystems that support subblock data units.

## Dependencies
It depends on the Linux crypto skcipher API, mempool, workqueues, slab caches, pagecache/folio APIs, fscrypt private policy/key structures, and keyring initialization implemented in other fscrypt objects.

## Integration Points
Block filesystems call these helpers during writeback, read completion, compressed-block encryption, and zeroout. `bio.c` uses bounce pages and crypt operations. `fname.c` shares `fscrypt_generate_iv()` for filename encryption.

## Risks
Alignment to the fscrypt data-unit size is mandatory; incorrect offsets corrupt data. IV-generation flags such as direct-key and inode-based IVs must stay synchronized with I/O merge limiting. Bounce-page pool initialization depends on filesystems setting `needs_bounce_pages` before using bounce-page helpers.

## Test/Build Signals
Validation includes encrypted file read/write round trips, data-unit-size alignment checks, direct-key and inode-IV policy coverage, bounce-page pool lazy initialization, workqueue decryption concurrency, and fault injection in skcipher operations.
