# Research: sources/linux/drivers/crypto/ti/dthev2-common.h

## Purpose
Defines the shared TI DTHEv2 driver contract used by the common platform code and the AES implementation. It centralizes constants, mode enums, device/transform/request structures, and helper declarations.

## Important APIs/data structures
- `enum dthe_aes_mode`: hardware mode selector for ECB/CBC/CTR/XTS/GCM/CCM.
- `struct dthe_data`: device-wide state holding MMIO base, crypto engine, and DMA channels.
- `struct dthe_list`: global device-list wrapper with spinlock.
- `struct dthe_tfm_ctx`: per-transform state including cached key, authsize, selected mode, and fallback handles.
- `struct dthe_aes_req_ctx`: per-request flag, padding scratch space, and completion.
- Function declarations: `dthe_get_dev()`, `dthe_copy_sg()`, `dthe_register_aes_algs()`, `dthe_unregister_aes_algs()`.

## Control flow
This header does not execute logic; it shapes the flow in the `.c` files by defining how platform state is shared with transform setup and request execution. `dthe_tfm_ctx` is the bridge from crypto API objects into device selection and fallback policy, while `dthe_aes_req_ctx` provides request-local synchronization and padding storage for DMA workers.

## Dependencies
- Linux crypto headers for AEAD, skcipher, hash, and crypto-engine types.
- DMA, MMIO, scatterlist, and delay infrastructure.
- AES sizing constants from `<crypto/aes.h>`.

## Integration points
- Included by `dthev2-common.c` and `dthev2-aes.c`.
- Defines the stable interface between platform probe/remove code and algorithm implementations.

## Risks
- `DTHE_MAX_KEYSIZE` is sized to the largest current algorithm requirement; adding larger modes would require coordinated updates.
- Unioned fallback handles in `struct dthe_tfm_ctx` assume callers initialize the correct side for the selected algorithm family.
- Request padding is fixed at two AES blocks, so future modes with larger auxiliary buffers would need structure changes.

## Test/build signals
- Primary signal is compile-time: all TI driver translation units depend on these type and prototype definitions lining up.
- No runtime logic lives here, but mismatches would surface quickly as registration, DMA, or transform initialization failures.
