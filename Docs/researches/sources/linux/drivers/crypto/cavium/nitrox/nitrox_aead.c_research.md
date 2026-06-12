# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_aead.c

## Purpose
- Implements Nitrox AEAD support for `gcm(aes)` and `rfc4106(gcm(aes))`, translating Linux AEAD requests into SE crypto requests for the Nitrox request manager.

## Important APIs/Data Structures
- Key setup and auth-size handlers: `nitrox_aes_gcm_setkey()`, `nitrox_aes_gcm_setauthsize()`, `nitrox_rfc4106_setkey()`, and `nitrox_rfc4106_setauthsize()`.
- Request assembly helpers: `alloc_src_sglist()`, `alloc_dst_sglist()`, `nitrox_set_creq()`, and `nitrox_rfc4106_set_aead_rctx_sglist()`.
- Completion handlers: `nitrox_aead_callback()` and `nitrox_rfc4106_callback()`.
- `nitrox_aeads[]` registers the exported AEAD algorithms.

## Control Flow
- For GCM encrypt/decrypt, the entry points validate associated-data length, copy the salt/IV into the device context, populate `nitrox_aead_rctx`, call `nitrox_set_creq()`, and submit through `nitrox_process_se_request()`.
- `nitrox_set_creq()` fills the SE request header, allocates temporary source/destination SG buffers, and points the request at the persistent hardware context handle.
- `nitrox_aead_init()` acquires the first Nitrox device and a DMA-backed crypto context; `nitrox_aead_exit()` zeroizes key material and frees the context.
- RFC4106 paths preprocess the scatterlists to separate the explicit IV/assoc data layout before reusing the generic request builder.

## Dependencies
- Uses Linux AEAD, scatterwalk, GCM, and crypto context APIs.
- Depends on `nitrox_common.h`, `nitrox_dev.h`, and `nitrox_req.h` plus request-manager support implemented elsewhere in the Nitrox subtree.

## Integration Points
- Registers into the kernel crypto API through `nitrox_register_aeads()` and `nitrox_unregister_aeads()`.
- Submits requests to the shared Nitrox SE request path exposed by `nitrox_process_se_request()`.
- Pulls the device/context lifecycle from `nitrox_common.h` and `nitrox_lib.c`.

## Risks
- The implementation allocates temporary SG descriptor buffers per request, so allocation pressure can directly fail crypto operations.
- GCM associated-data support is explicitly capped at 512 bytes for the plain GCM path.
- Several paths depend on request-context helper variants such as `aead_request_ctx_dma()` and external request structures not shown in this subset, so ABI drift elsewhere would break this file.

## Test/Build Signals
- Build signal: successful linkage against the Nitrox request layer and AEAD crypto API.
- Runtime signal: exported `gcm(aes)` and `rfc4106(gcm(aes))` algorithms should initialize, submit asynchronously, and complete with proper cleanup through the callbacks.
