# Research: sources/linux/drivers/crypto/intel/keembay/ocs-hcu.c

## Purpose
This file is the low-level Keem Bay HCU helper. It abstracts register programming, DMA-linked-list management, interrupt synchronization, intermediate hash-state save/restore, one-shot digesting, and full-hardware HMAC execution.

## Important APIs/Data Structures
- `struct ocs_hcu_dma_entry` and `struct ocs_hcu_dma_list` represent the HCU-specific coherent DMA list format.
- Exported helpers include `ocs_hcu_dma_list_alloc/free/add_tail`, `ocs_hcu_hash_init/update/finup/final`, `ocs_hcu_digest`, `ocs_hcu_hmac`, and `ocs_hcu_irq_handler`.
- `struct ocs_hcu_hash_ctx` and `struct ocs_hcu_idata` are manipulated here to preserve intermediate chain state and message-length accounting across updates.

## Control Flow
- The helper configures the hardware with `ocs_hcu_hw_cfg()`, optionally restoring prior intermediate state with `ocs_hcu_set_intermediate_data()`.
- DMA-driven update/final paths use `ocs_hcu_ll_dma_start()`, which arms IRQs, points hardware at the linked-list head, starts processing, and waits for completion.
- `ocs_hcu_hash_update()` stores the new intermediate state after partial processing; `ocs_hcu_hash_finup()` and `ocs_hcu_hash_final()` instead retrieve the final digest.
- `ocs_hcu_digest()` is the one-shot path for a linear buffer rather than a linked list.
- `ocs_hcu_hmac()` programs the hardware key, runs a terminated DMA hash, clears the key registers, and returns the digest.
- `ocs_hcu_irq_handler()` unifies HCU-done and DMA-done signaling while flagging hardware error IRQs.

## Dependencies
- MMIO, DMA mapping, polling, interrupts, and completion primitives.
- The internal interface declarations in `ocs-hcu.h`.
- The higher-level request management in `keembay-ocs-hcu-core.c`.

## Integration Points
- Acts as the only low-level execution backend for the Keem Bay HCU `ahash` driver.
- Provides both streaming-hash support and direct one-shot helper entry points, which the core code chooses between depending on request shape.

## Risks
- Intermediate-state handling is subtle; if message-length fields or chain words are mishandled, multi-update hashes will diverge from software results.
- Key clearing for HMAC is explicit and easy to regress.
- IRQ error consolidation into a single `irq_err` boolean loses some detail, which can complicate debugging low-level hardware faults.

## Test/Build Signals
- Built into the composite HCU module under `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_HCU`.
- Runtime correctness depends on matching software digest/HMAC results for all supported algorithms, especially across update/final boundaries.
- Stress testing should include DMA-list growth, error IRQ injection, and zero-data finalization.
