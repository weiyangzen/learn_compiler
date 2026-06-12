# Research: sources/linux/drivers/crypto/qce/skcipher.c

## Purpose
Implements QCE asynchronous skcipher support for AES, DES, and 3DES in ECB/CBC/CTR/XTS modes, including SG/DMA preparation, IV result handling, and software fallback selection for unsupported AES cases.

## Important APIs/Data Structures
- Completion/execution:
  - `qce_skcipher_async_req_handle()`
  - `qce_skcipher_done()`
  - `qce_skcipher_crypt()`
- Key setup:
  - `qce_skcipher_setkey()`
  - `qce_des_setkey()`
  - `qce_des3_setkey()`
- Lifecycle:
  - `qce_skcipher_init()`
  - `qce_skcipher_init_fallback()`
  - `qce_skcipher_exit()`
- Registration helpers and static `skcipher_def[]` table for all supported algorithms.

## Control Flow
- `qce_skcipher_encrypt()` and `qce_skcipher_decrypt()` both route through `qce_skcipher_crypt()`, which sets direction flags, validates block-size constraints, and decides whether to use hardware or fallback.
- AES fallback is used for AES-192, some XTS edge cases, or requests below `aes_sw_max_len`; DES/3DES key verification rejects weak/invalid keys directly.
- Hardware-bound requests are enqueued into the QCE core queue.
- `qce_skcipher_async_req_handle()` computes SG lengths, constructs a destination SG table with the result dump appended, DMA maps source/destination, prepares paired DMA transfers, and starts the hardware via `qce_start()`.
- `qce_skcipher_done()` terminates DMA, unmaps SGs, frees the synthetic destination table, checks status, copies the updated IV/counter state out of the result dump, and completes through `async_req_done`.

## Dependencies
- Uses shared QCE DMA/core/common helpers and Linux skcipher APIs.
- AES fallback allocation uses `crypto_alloc_skcipher()` with `CRYPTO_ALG_NEED_FALLBACK`.

## Integration Points
- Registers eight skcipher algorithms: AES ECB/CBC/CTR/XTS, DES ECB/CBC, and 3DES ECB/CBC.
- The XTS mode depends on `common.c` for data-unit size programming and IV byte reversal.
- Exposes module parameter `aes_sw_max_len` to tune when small AES/XTS requests stay in software.

## Risks
- In-place requests use bidirectional DMA mappings and shared source/destination SG assumptions; mistakes there would corrupt buffers silently.
- AES-192 and some XTS key/data patterns never hit hardware, so performance characteristics vary by request shape.
- 3DES explicitly rejects repeated subkeys instead of falling back, which is a deliberate compatibility tradeoff.

## Test/Build Signals
- Registration success for the eight algorithms is the basic integration signal.
- Behavioral tests should cover fallback-triggering AES cases, in-place vs separate dst buffers, and IV update correctness after CTR/CBC operations.
