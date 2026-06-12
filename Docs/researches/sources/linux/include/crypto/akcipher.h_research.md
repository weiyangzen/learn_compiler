# Research: sources/linux/include/crypto/akcipher.h

## Purpose
Defines the public-key cipher API for algorithms such as RSA, including request layout, transform wrapper, algorithm callbacks, and key-operation helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_AKCIPHER_H`. Important data structures/types include `akcipher_request`, `crypto_akcipher`, `akcipher_alg`. Important callable APIs include `crypto_alloc_akcipher`, `crypto_akcipher_tfm`, `__crypto_akcipher_alg`, `__crypto_akcipher_tfm`, `crypto_akcipher_alg`, `crypto_akcipher_reqsize`, `akcipher_request_set_tfm`, `crypto_akcipher_reqtfm`, `crypto_free_akcipher`, `akcipher_request_alloc`, `akcipher_request_free`, `akcipher_request_set_callback`, `akcipher_request_set_crypt`, `crypto_akcipher_maxsize`, `crypto_akcipher_encrypt`, `crypto_akcipher_decrypt`.

## Control Flow
Callers allocate an akcipher transform, set public or private key material, allocate a request with source/destination scatterlists and lengths, then invoke encrypt/decrypt or synchronous wrappers. Drivers update `dst_len` with actual or required output length.

## Dependencies
Direct includes are `linux/atomic.h`, `linux/crypto.h`.

## Integration Points
Public-key crypto providers, asymmetric key handling, signature/encryption users, and scatterlist request infrastructure.

## Risks
Destination sizing and key encoding are common failure points. Callers must check updated `dst_len` and algorithm errors, and drivers must not overrun undersized scatterlists.

## Test/Build Signals
RSA/akcipher selftests, key encode/decode tests, and insufficient-buffer cases validate the API.
