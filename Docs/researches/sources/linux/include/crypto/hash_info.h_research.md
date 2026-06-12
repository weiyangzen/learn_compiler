# Research: sources/linux/include/crypto/hash_info.h

## Purpose
Declares digest-size constants and lookup tables mapping kernel hash algorithm identifiers to names and digest sizes.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_HASH_INFO_H`, `RMD128_DIGEST_SIZE`, `RMD160_DIGEST_SIZE`, `RMD256_DIGEST_SIZE`, `RMD320_DIGEST_SIZE`, `WP512_DIGEST_SIZE`, `WP384_DIGEST_SIZE`, `WP256_DIGEST_SIZE`, `TGR128_DIGEST_SIZE`, `TGR160_DIGEST_SIZE`, `TGR192_DIGEST_SIZE`, `SM3256_DIGEST_SIZE`.

## Control Flow
No runtime flow exists in the header; users index the exported arrays by `HASH_ALGO_*` ids.

## Dependencies
Direct includes are `crypto/sha1.h`, `crypto/sha2.h`, `crypto/sha3.h`, `crypto/md5.h`, `crypto/streebog.h`, `uapi/linux/hash_info.h`.

## Integration Points
Integrity, key, IMA/EVM, signature, and crypto code that maps hash ids to algorithm strings or digest lengths.

## Risks
Array ordering must match the enum from `uapi/linux/hash_info.h`; mismatch causes wrong digest allocation or algorithm selection.

## Test/Build Signals
Builds with UAPI hash ids and runtime integrity/hash selection tests validate the mapping.
