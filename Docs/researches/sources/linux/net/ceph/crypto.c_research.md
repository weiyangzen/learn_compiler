# Research: sources/linux/net/ceph/crypto.c

## Purpose
Implements libceph crypto key decoding/preparation/destruction, encryption/decryption wrappers for AES-CBC and AES256KRB5, HMAC support, scatterlist setup, and the kernel key type `ceph`.

## Important APIs and Data Structures
Key APIs are `ceph_crypto_key_prepare()`, `ceph_crypto_key_clone()`, `ceph_crypto_key_decode()`, `ceph_crypto_key_unarmor()`, `ceph_crypto_key_destroy()`, `ceph_crypt()`, `ceph_crypt_data_offset()`, `ceph_crypt_buflen()`, `ceph_hmac_sha256()`, `ceph_crypto_init()`, and `ceph_crypto_shutdown()`. `struct ceph_crypto_key` stores type, creation time, raw key bytes, and prepared AES or Kerberos transforms.

## Control Flow
Decode reads type, timestamp, length, copies key bytes, and zeroes source bytes. Prepare allocates AES-CBC skcipher or KRB5 AEAD transforms for provided key usages. `ceph_crypt()` dispatches to AES padding encryption/decryption or KRB5 encrypt/decrypt, using scatterlists over kmalloc/vmalloc memory. Keyring preparse decodes a payload into `struct ceph_crypto_key`; init registers the key type.

## Dependencies
Depends on Linux crypto APIs for skcipher, KRB5, SHA256 HMAC helpers, keyrings, scatterlists, Ceph armor/decode helpers, and NOIO allocation guards.

## Integration Points
Used by CephX authentication, secure messenger modes, mount secret parsing, and keyring lookup in `ceph_common.c`. Kconfig selects the required crypto algorithms.

## Risks
Sensitive data handling is central: decoded input and keys must be zeroed/freed with sensitive helpers. AES padding validation returns `-EPERM` on bad padding. KRB5 usage-slot bounds must match caller-provided key-usage arrays. Scatterlist setup handles vmalloc and linear memory differently.

## Test/Build Signals
Validate key type registration, inline and keyring secret decode, AES and AES256KRB5 encrypt/decrypt round trips, bad padding, zero/truncated keys, vmalloc buffer crypt, HMAC output, and init/shutdown ordering.
