# Research: sources/linux/security/integrity/evm/evm.h

## Purpose
This header defines EVM-local flags, per-inode cache storage, protected xattr list types, and internal function prototypes.

## Important APIs/data structures
- Initialization flags include `EVM_INIT_HMAC`, `EVM_INIT_X509`, `EVM_ALLOW_METADATA_WRITES`, `EVM_SIGV3_REQUIRED`, and `EVM_SETUP_COMPLETE`.
- `struct xattr_list` represents protected xattr names and enable state.
- `struct evm_iint_cache` stores EVM flags, cached integrity status, and metadata inode attributes.
- `evm_iint_inode()` locates EVM data in the LSM inode blob.
- `struct evm_digest` carries digest metadata plus max digest bytes.

## Control flow
The header does not implement control flow, but it establishes how EVM source files share state. Inline cache lookup returns `NULL` if the inode lacks security storage; otherwise it offsets into the blob using `evm_blob_sizes`.

## Dependencies
It depends on Linux xattr/security headers, shared integrity definitions, LSM blob sizing, and IMA digest constants.

## Integration points
`evm_main.c`, `evm_crypto.c`, and `evm_secfs.c` share `evm_initialized`, `evm_hmac_attrs`, `evm_config_xattrnames`, and crypto/update helpers through this header. LSM blob allocation uses the declared `evm_blob_sizes`.

## Risks
Flag semantics are global and bitmask based; misuse can accidentally allow metadata writes, require v3 signatures, or mark setup complete. Blob offset correctness depends on LSM infrastructure honoring `evm_blob_sizes`.

## Test/build signals
Compile-time validation occurs through cross-file symbol resolution and LSM blob size usage. Runtime signals include correct per-inode status caching and initialized flags reported through securityfs.
