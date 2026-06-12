# Research: sources/linux/arch/arm64/crypto/aes-glue.c

## Purpose
This file is the shared arm64 AES skcipher glue used by both the Crypto Extensions and NEON backends. It registers multiple AES modes with the Linux crypto API and adapts scatterlist-based requests to backend-specific block routines.

## Important APIs/data structures
The important structures are `struct crypto_aes_xts_ctx`, `struct crypto_aes_essiv_cbc_ctx`, and the `aes_algs[]` table of `struct skcipher_alg`. Key functions include `skcipher_aes_setkey`, `xts_set_key`, `essiv_cbc_set_key`, the per-mode handlers for ECB/CBC/CTR/XCTR/XTS/CTS-CBC/ESSIV-CBC, and the module init/exit functions `aes_init` and `aes_exit`.

## Control flow
At compile time the file selects either CE or NEON helper symbols based on `USE_V8_CRYPTO_EXTENSIONS`. At runtime, setkey handlers expand keys and validate compound modes, request handlers walk scatterlists with `skcipher_walk_virt`, process full blocks under `scoped_ksimd()`, and use subrequests plus `scatterwalk_ffwd()` for awkward cases like CTS and XTS tails. The module finally registers all algorithms through `crypto_register_skciphers()`.

## Dependencies
It depends on generic AES helpers, SHA-256 for ESSIV key derivation, XTS key verification, the Linux skcipher API, scatterwalk helpers, and SIMD management. In the CE build it also depends on CPU feature gating for AES instructions.

## Integration points
This is the runtime center of the arm64 AES block-mode modules built by `aes-glue-ce.c` and `aes-glue-neon.c`. It exposes standard crypto API names such as `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `xts(aes)`, `xctr(aes)`, `cts(cbc(aes))`, and `essiv(cbc(aes),sha256)`.

## Risks
The complicated parts are tail handling, in-place vs out-of-place scatterlists, and compound-mode key setup. The include-template design also means backend-specific behavior is split across preprocessor conditionals rather than separate source files.

## Test/build signals
Signals include successful registration and unregistration of the skcipher table, correct algorithm priorities between CE and NEON backends, and passing crypto self-tests for all supported AES modes including partial-tail CTS/XTS and ESSIV derivation.
