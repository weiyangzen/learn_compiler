# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_algs.c

## Purpose
Implements the VF-side Linux crypto algorithms for OcteonTX CPT. It translates skcipher and AEAD API requests into CPT request buffers, selects a suitable SE VF device, performs key setup and HMAC pad preparation, registers the exported algorithms, and completes asynchronous requests on callback.

## Important APIs/Data Structures
- Device selection state lives in `struct cpt_device_desc`, `struct cpt_device_table`, `se_devices`, and `ae_devices`.
- Request assembly uses `struct otx_cpt_req_ctx`, `struct otx_cpt_fc_ctx`, `struct otx_cpt_aead_ctx`, and the `struct otx_cpt_req_info` carried inside them.
- Main request paths are `cpt_enc_dec()` for skcipher and `cpt_aead_enc_dec()` for AEAD.
- Key and algorithm setup functions include `otx_cpt_skcipher_xts_setkey()`, `cpt_aes_setkey()`, `cpt_des_setkey()`, `aead_hmac_init()`, and `otx_cpt_aead_gcm_aes_setkey()`.
- Registration lifecycle is handled by `otx_cpt_crypto_init()` and `otx_cpt_crypto_exit()`.

## Control Flow
- During VF probe, `otx_cpt_crypto_init()` records the device in the per-engine-type tables and, when all expected SE VFs are present, registers the exported skcipher and AEAD algorithms.
- A skcipher request zeroes control words, builds context and SG input/output lists, selects a SE device with `get_se_device()`, and submits asynchronously through `otx_cpt_do_request()`.
- AEAD requests similarly build either flexi-crypto or HMAC-only request layouts depending on cipher type, then submit via the same request manager.
- Callbacks reclaim request DMA state, optionally copy back IV state for CBC modes, validate null-cipher HMAC comparisons, and complete the Linux async request.

## Dependencies
- Depends on the Linux crypto API for skcipher, AEAD, shash, authenc key parsing, XTS key validation, and scatterwalk helpers.
- Uses VF request-manager services from `otx_cptvf_reqmgr.c` and VF runtime/device information from `otx_cptvf.h`.

## Integration Points
- Supplies the externally visible algorithms that consumers of the kernel crypto API use on OcteonTX VFs.
- Relies on `otx_cptvf_main.c` to provide ready VFs and on the PF/VF mailbox flow to classify them as SE or AE capable.
- Uses only SE devices for the implemented symmetric crypto paths in this file.

## Risks
- The request packing logic is highly format-sensitive; mistakes in offsets, lengths, or opcode fields will show up as opaque hardware or microcode errors.
- Algorithm registration is gated on all expected SE VFs appearing, so partial SR-IOV configurations can change whether algorithms are visible.
- Manual null-cipher HMAC verification and IV copyback add software-side post-processing that can diverge from hardware assumptions.
- Several paths assume SG buffers are directly accessible with `sg_virt()`, which constrains valid request shapes.

## Test/Build Signals
- Build signal: this file contributes most of the exported VF crypto functionality.
- Runtime signals include successful registration of the listed skcipher and AEAD algorithms, correct encryption/decryption, truncated HMAC behavior, and proper cleanup on request completion.
- Good regression tests include CBC in-place decrypt IV handling, GCM key-plus-salt setup, authenc HMAC pad generation, and algorithm unregister behavior while references remain.
