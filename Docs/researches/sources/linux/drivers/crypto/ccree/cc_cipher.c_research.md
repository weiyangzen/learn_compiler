# Research: sources/linux/drivers/crypto/ccree/cc_cipher.c

## Purpose
This file implements CryptoCell synchronous-key cipher support through the Linux `skcipher` API. It handles transform initialization, user and protected key setup, ESSIV fallback behavior, descriptor emission for multiple block/stream modes, async completion, and algorithm registration.

## Important APIs/Data Structures
- `struct cc_cipher_ctx`: per-transform state including driver pointer, key metadata, flow/cipher modes, protected-key interpretation, ESSIV helper transforms, and fallback state.
- Key representations:
  - `struct cc_user_key_info` for DMA-mapped user keys.
  - `struct cc_hw_key_info` for hardware key slots.
  - `struct cc_cpp_key_info` for policy-protected CPP slots.
- `cc_cipher_init()` / `cc_cipher_exit()`: allocate and map the key buffer, set request size, and initialize ESSIV helper transforms if needed.
- `cc_cipher_setkey()` / `cc_cipher_sethkey()`: set unprotected keys or parse protected-key tokens.
- `cc_cipher_process()`: main encrypt/decrypt path that validates data length, chooses software fallback if enabled, maps DMA, emits descriptors, and submits the request.
- Descriptor helpers: `cc_setup_state_desc()`, `cc_setup_key_desc()`, `cc_setup_xex_state_desc()`, `cc_setup_flow_desc()`, and `cc_setup_readiv_desc()`.
- `cc_cipher_alloc()` / `cc_cipher_free()`: register and unregister the static `skcipher_algs[]` table.

## Control Flow
- Transform init copies mode metadata from `struct cc_crypto_alg`, sizes the request context, allocates a DMA-visible key buffer, and for ESSIV allocates a SHA-256 shash plus a fallback `skcipher` transform.
- `cc_cipher_setkey()` validates key size, checks DES and XTS weak-key rules, handles ESSIV by hashing the data key into a second half of the internal key buffer, and updates DMA visibility with `dma_sync_single_for_cpu/device()`.
- `cc_cipher_sethkey()` interprets a packed `struct cc_hkey_info` token, validates the derived key size, and converts slot numbers into hardware-key or CPP-key metadata while enforcing mode and hardware-revision restrictions.
- Encrypt/decrypt entry points zero the request context and call `cc_cipher_process()`.
- `cc_cipher_process()` validates payload size, short-circuits zero-length requests, optionally delegates unsupported ESSIV key sizes to the fallback transform, duplicates the IV into DMA-safe memory, maps all request buffers via `cc_map_cipher_request()`, builds up to six hardware descriptors, and submits asynchronously with `cc_send_request()`.
- Completion returns through `cc_cipher_complete()`, which unmaps DMA, copies the next IV back to the caller buffer, frees the duplicated IV, and completes the Linux request.
- Driver startup calls `cc_cipher_alloc()`, which filters the static algorithm table by hardware revision, supported standards body, and security-disable state before registering each algorithm.

## Dependencies
- Depends on `cc_driver.h` for driver context, algorithm wrapper structs, flow-mode enums, and priority constants.
- Uses `cc_buffer_mgr.h` for request DMA mapping.
- Uses `cc_request_mgr.h` for async submission.
- Uses Linux crypto helpers from `<crypto/internal/skcipher.h>`, `<crypto/internal/des.h>`, `<crypto/xts.h>`, and `<crypto/sm4.h>`.

## Integration Points
- Registers a broad mode set: AES, DES, 3DES, SM4, XTS, CBC-CTS, CTR, ESSIV, plus protected-key variants such as `xts(paes)` and `cbc(psm4)`.
- Consumes `drvdata->alg_list`, which is later walked by `cc_cipher_free()` during driver teardown from `cc_driver.c`.
- CPP-key requests mark `cc_req.cpp` so the request manager can route policy-protected operations specially.
- ESSIV support couples software SHA-256 hashing with hardware encryption, making this file a mixed hardware/software path.

## Risks
- Protected-key token parsing is security sensitive; incorrect slot validation would expose the wrong key source.
- ESSIV has a split implementation with a software-derived secondary key and a fallback transform for unsupported sizes, increasing behavioral complexity.
- `cc_setup_flow_desc()` marks policy-protected and ECB requests as last-descriptor cases; mistakes in this logic could break request completion signaling.
- The request context contains both a DMA-mapped IV pointer and optional fallback request storage, so reqsize calculation must stay aligned with fallback usage.

## Test/Build Signals
- Build signal: `skcipher_algs[]` statically enumerates supported algorithms and their key/IV bounds.
- Runtime signal: debug logs cover initialization, key setup, registration, and DMA setup.
- Failure signal: invalid key sizes, weak DES/XTS keys, unsupported protected-key modes, and fallback-allocation failures are all surfaced explicitly.
- Registration signal: `cc_cipher_alloc()` logs per-algorithm registration success and filters by hardware revision and security mode.

