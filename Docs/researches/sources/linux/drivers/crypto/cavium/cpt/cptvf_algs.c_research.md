# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf_algs.c

## Purpose
- Exposes the CPT VF as a Linux skcipher provider for AES and 3DES modes by translating skcipher requests into CPT request-manager submissions.

## Important APIs/Data Structures
- `struct cpt_device_handle dev_handle` stores up to 16 VF device pointers and uses `dev_count` to decide when to register/unregister algorithms.
- Request-building helpers include `create_ctx_hdr()`, `create_input_list()`, `create_output_list()`, `store_cb_info()`, and `cvm_enc_dec()`.
- Key-management helpers include `cvm_xts_setkey()`, `cvm_validate_keylen()`, and the AES/3DES mode-specific `setkey` wrappers.
- `algs[]` declares the exported `xts(aes)`, `cbc(aes)`, `ecb(aes)`, `cbc(des3_ede)`, and `ecb(des3_ede)` implementations.

## Control Flow
- A crypto request enters via `cvm_encrypt()` or `cvm_decrypt()`, which call `cvm_enc_dec()`.
- `cvm_enc_dec()` clears per-request state, builds CPT input/output scatter-gather lists and the flexi-crypto context payload, picks a VF device by `smp_processor_id()`, and submits through `cptvf_do_request()`.
- Completion returns through `cvm_callback()`, which completes the Linux async request with `crypto_request_complete()`.
- `cvm_crypto_init()` records the VF pointer and registers algorithms only when `dev_count == 3`; `cvm_crypto_exit()` unregisters when the last device goes away.

## Dependencies
- Uses Linux crypto API headers for skcipher, AES, DES, XTS, and async request handling.
- Depends on `cptvf.h` and `cptvf_algs.h` for request and context layouts, plus `cptvf_do_request()` from the request manager path.

## Integration Points
- Sits on top of `cptvf_reqmanager.c`, which performs DMA mapping and command submission.
- Registers algorithms into the kernel crypto API, making the VF usable by higher-level consumers.

## Risks
- Device selection via `dev_handle.cdev[smp_processor_id()]` assumes CPU IDs map safely into populated VF slots; sparse CPU topologies can produce NULL device usage.
- Algorithm registration is gated by `dev_count == 3`, which is an unusual policy and means one or two VF instances do not register any algorithms.
- Request assembly uses `sg_virt()` and assumes the scatterlists are CPU-addressable, not highmem-only.

## Test/Build Signals
- Build signal: successful linkage against the crypto API and VF request manager.
- Runtime signal: algorithms should appear in the crypto API once enough VFs are initialized, and encrypt/decrypt requests should complete asynchronously through the callback path.
