# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_algs.c

## Purpose
Implements the QAT symmetric crypto Linux-crypto front end for AEAD `authenc(hmac(sha1|sha256|sha512),cbc(aes))` and skcipher `cbc(aes)`, `ctr(aes)`, and `xts(aes)` operations, including content-descriptor construction, request marshalling, completion handling, fallback cases, and algorithm registration.

## Important APIs/data structures
Key structures are `struct qat_alg_cd`, `struct qat_alg_aead_ctx`, and `struct qat_alg_skcipher_ctx`. Important functions include session builders `qat_alg_aead_init_enc_session()`, `qat_alg_aead_init_dec_session()`, `qat_alg_skcipher_init_enc()`, `qat_alg_skcipher_init_dec()`, request paths `qat_alg_aead_enc()`, `qat_alg_aead_dec()`, `qat_alg_skcipher_encrypt()`, `qat_alg_skcipher_decrypt()`, the common completion path `qat_alg_callback()`, and registration functions `qat_algs_register()`/`qat_algs_unregister()`. It depends heavily on `icp_qat_fw_la.h`, `icp_qat_hw.h`, `qat_bl.h`, and `qat_algs_send.h`.

## Control flow
At `setkey` time, the code allocates DMA-coherent content descriptors, chooses a QAT instance, validates keys, and builds request templates plus chained cipher/auth control headers. At request time, it converts source and destination scatterlists into DMA-mapped buffer lists, clones the prebuilt firmware template into a per-request object, fills opaque pointers, addresses, lengths, and IV material, and sends the request through `qat_alg_send_sym_message()`. The firmware response comes back via `qat_alg_callback()`, which recovers the `qat_crypto_request` from `opaque_data`, dispatches either `qat_aead_alg_callback()` or `qat_skcipher_alg_callback()`, frees DMA mappings, updates IV state for streaming modes, completes the Linux crypto request, and drains the backlog queue.

## Dependencies
Depends on Linux crypto core APIs, DMA mapping, scatterwalk helpers, AES/HMAC helper routines, QAT instance management in `qat_crypto.h`, transport send logic in `qat_algs_send.c`, and the LA firmware protocol/hardware descriptor definitions.

## Integration points
This is the symmetric service bridge between the Linux crypto API and QAT firmware. It uses buffer-list helpers from `qat_bl.c`, congestion/backlog handling from `qat_algs_send.c`, and transport rings created elsewhere. Capability checks from `icp_qat_hw.h` affect AES V2 special cases for XTS and CTR.

## Risks
Descriptor layout is subtle, especially the auth-state placement, slice chaining IDs, and AES V2/XTS key handling. The XTS path falls back for AES-192-XTS and has special tweak handling for AES V2 hardware, so regression risk is concentrated there. Because request templates are cloned and patched in place, any missed field reset would leak stale metadata across requests.

## Test/build signals
Build signals include successful registration of `qat_skciphers` and `qat_aeads`. Runtime signals are passing Linux crypto tests for CBC/CTR/XTS and AEAD variants, correct IV evolution across requests, and absence of `-EBADMSG` or `-EINVAL` completions under valid inputs.
