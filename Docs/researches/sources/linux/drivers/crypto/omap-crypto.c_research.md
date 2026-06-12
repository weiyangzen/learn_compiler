# Research: sources/linux/drivers/crypto/omap-crypto.c

## Purpose
Implements shared scatterlist alignment and cleanup helpers for OMAP crypto drivers. The file centralizes the “copy or reframe SGs so hardware DMA constraints are met” logic used by the OMAP DES/AES family.

## Important APIs/Data Structures
- `omap_crypto_align_sg()`: main exported helper that validates or rewrites an SG list for alignment, length, and single-entry constraints.
- `omap_crypto_cleanup()`: exported teardown helper that optionally copies data back and frees temporary pages or SG arrays.
- Internal helpers:
  - `omap_crypto_check_sg()`: validates alignment, DMA zone, SG count, and total length.
  - `omap_crypto_copy_sgs()`: allocates a contiguous bounce buffer and optionally copies/zero-pads payload data.
  - `omap_crypto_copy_sg_lists()`: clones SG metadata into a trimmed list without copying payload bytes.
  - `omap_crypto_copy_data()`: copies result bytes from temporary buffers back to the original destination SG.

## Control Flow
- Callers pass source or destination SGs, total length, block size, and policy flags into `omap_crypto_align_sg()`.
- `omap_crypto_align_sg()` clears prior copy-state bits, validates alignment unless forced to copy, then chooses one of three paths:
  - direct use when already valid;
  - `omap_crypto_copy_sgs()` when payload bytes must be bounced into aligned pages;
  - `omap_crypto_copy_sg_lists()` when only SG shape/length needs rewriting.
- After the hardware request completes, callers invoke `omap_crypto_cleanup()` with the same flag-shift domain so copied data is written back and allocated memory is freed.

## Dependencies
- Uses scatterlist helpers from `<linux/scatterlist.h>` and `<crypto/scatterwalk.h>`.
- Depends on flag definitions from `omap-crypto.h`.
- Uses page allocation, `kmap_atomic()`, and dcache flushing primitives from core kernel memory APIs.

## Integration Points
- Exported with `EXPORT_SYMBOL_GPL` for reuse by `omap-des.c` and likely the AES driver.
- Designed around per-direction flag-shift fields stored in each hardware device’s `flags` bitmap.
- Supports driver policies like `OMAP_CRYPTO_FORCE_COPY`, `OMAP_CRYPTO_ZERO_BUF`, and `OMAP_CRYPTO_FORCE_SINGLE_ENTRY`.

## Risks
- `get_order(len)` cleanup assumes the same rounded size used on allocation paths; caller length mismatches can free the wrong extent.
- `CONFIG_ZONE_DMA` filtering can force fallback/copy behavior on systems where pages are not DMA-zone backed.
- `omap_crypto_copy_data()` walks both SG lists manually; malformed or mismatched lists can truncate copy-back without a hard error.

## Test/Build Signals
- The file exports exactly the two helpers consumed by higher-level drivers, so unresolved symbols would show integration breakage quickly.
- Correct behavior is indirectly signaled by DES/AES requests succeeding on unaligned buffers and in-place operations.
