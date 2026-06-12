# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-cipher.c

## Purpose
Implements skcipher offload for the Allwinner sun8i Crypto Engine, including request fallback, DMA descriptor preparation, and crypto-engine queued execution.

## Important APIs/Data Structures
- `sun8i_ce_cipher_need_fallback()`: filters requests that exceed SG limits or violate alignment/length constraints.
- `sun8i_ce_cipher_prepare()` / `sun8i_ce_cipher_unprepare()`: map keys, IVs, and scatterlists into a `struct ce_task`.
- `sun8i_ce_cipher_do_one()`: crypto-engine worker that runs one prepared request on a chosen hardware flow.
- Front-end entrypoints `sun8i_ce_skencrypt()` and `sun8i_ce_skdecrypt()`
- TFM/key helpers `sun8i_ce_cipher_init()/exit()`, `sun8i_ce_aes_setkey()`, `sun8i_ce_des3_setkey()`

## Control Flow
Encrypt/decrypt entrypoints mark direction, choose a hardware flow with `sun8i_ce_get_engine_number()`, and either hand the request to a software fallback or queue it on a `crypto_engine`. The engine worker prepares a CE task by DMA-mapping the key, IV, and SGs, encoding mode-specific control words and per-SG lengths, then calls `sun8i_ce_run_task()`. Unprepare unmaps all DMA objects, restores or advances IV state, and finalizes the skcipher request back into the crypto-engine framework.

## Dependencies
Depends on the sun8i CE core/header for task layout, flow selection, and engine execution, plus the Linux skcipher API, DMA mapping, scatterwalk helpers, runtime PM, and DES3 key validation.

## Integration Points
This file is one half of the base sun8i CE driver object and expects the core file to provide device discovery, `struct sun8i_ce_dev`, flow engines, hardware variants, and `sun8i_ce_run_task()`. It also relies on crypto-engine infrastructure rather than executing synchronously in caller context.

## Risks
The hardware path is DMA- and SG-shape-sensitive: unsupported SG counts, short IV-related lengths, or non-word alignment force fallback. Error unwinding must correctly unmap partially mapped resources. Because IV data is bounced and restored manually, CBC state handling is another correctness hotspot.

## Test/Build Signals
Built whenever `CONFIG_CRYPTO_DEV_SUN8I_CE` is enabled. Debug builds track fallback reasons and request counts. Good coverage includes aligned versus unaligned SGs, in-place versus separate src/dst buffers, all supported AES key sizes, DES3 validation, and crypto-engine queue execution.
