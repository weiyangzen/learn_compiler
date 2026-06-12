# Research: sources/linux/drivers/mmc/core/crypto.c

## Purpose
Adds MMC inline encryption glue. It registers a host crypto profile with a block request queue, reprograms keys after reset, and copies block-layer crypto context into MMC requests before dispatch.

## Important APIs/Data Structures
- `mmc_crypto_set_initial_state()` reprograms all keys when a crypto-capable host may have lost hardware key state.
- `mmc_crypto_setup_queue()` registers `host->crypto_profile` with the block request queue.
- `mmc_crypto_prepare_req()` maps a request's `crypt_ctx` and keyslot index into `struct mmc_request`.
- Uses `MMC_CAP2_CRYPTO` to gate host support.

## Control Flow
Queue setup calls `mmc_crypto_setup_queue()` so blk-crypto can use the host's inline crypto profile. Before an MMC queue request is issued, `mmc_crypto_prepare_req()` checks whether the originating block request has crypto context; if so, it records the context and optional keyslot index in the embedded MMC request. Reset/initialization paths call `mmc_crypto_set_initial_state()` to reprogram hardware keys.

## Dependencies
Depends on `CONFIG_MMC_CRYPTO`, block inline encryption (`linux/blk-crypto.h`), public MMC host definitions, and MMC queue request structures from `queue.h`.

## Integration Points
Built into `mmc_core` when `CONFIG_MMC_CRYPTO=y`. Called by host/core reset paths and queue preparation used by `mmc_block`.

## Risks
The file assumes host drivers correctly initialize `host->crypto_profile` and advertise `MMC_CAP2_CRYPTO` only when hardware support is ready. Missing key reprogramming after reset can silently corrupt encrypted I/O. Incorrect keyslot index propagation would send requests with the wrong hardware key.

## Test/Build Signals
Build requires `CONFIG_MMC_CRYPTO` and `CONFIG_BLK_INLINE_ENCRYPTION`. Runtime signals include blk-crypto queue registration, encrypted block requests carrying crypto context into `mmc_request`, successful I/O after reset with keys reprogrammed, and no crypto setup on hosts without `MMC_CAP2_CRYPTO`.
