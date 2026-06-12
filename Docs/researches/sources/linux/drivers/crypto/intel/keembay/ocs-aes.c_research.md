# Research: sources/linux/drivers/crypto/intel/keembay/ocs-aes.c

## Purpose
This file is the low-level hardware helper for the Keem Bay OCS AES/SM4 engine. It knows the MMIO register map, IRQ behavior, DMA-linked-list format, and the sequencing rules for ECB/CBC/CTR/CTS/GCM/CCM operations.

## Important APIs/Data Structures
- `struct ocs_dma_linked_list` is the packed DMA descriptor format written for the engine.
- Exported helpers are `ocs_aes_set_key()`, `ocs_aes_op()`, `ocs_aes_gcm_op()`, `ocs_aes_ccm_op()`, `ocs_create_linked_list_from_sg()`, and `ocs_aes_irq_handler()`.
- The file defines many register offsets and bitfields for AES control, DMA control, tag registers, and performance counters.

## Control Flow
- `ocs_aes_set_key()` programs the key registers after choosing key-size and cipher-specific encoding.
- `ocs_aes_op()` handles non-AEAD modes: validate inputs, initialize the engine, write IV state if needed, start the engine, configure source/destination DMA linked lists, wait for completion IRQ, and read back CTR IV state.
- `ocs_aes_gcm_op()` separately processes AAD and payload, writes `J0`, programs length registers, waits for AAD drain, then reads back the authentication tag.
- `ocs_aes_ccm_op()` performs more intricate sequencing: writes the `B0` block and encoded AAD length, streams AAD, processes payload, delays for decrypt-tag timing constraints, and compares or emits tags.
- `ocs_create_linked_list_from_sg()` converts mapped scatterlists into the engine's descriptor format, which is the key bridge from Crypto API requests to hardware DMA.
- IRQ handling clears AES and DMA interrupt status, records DMA error masks, and completes the waiting request.

## Dependencies
- MMIO, DMA mapping, scatterlist helpers, endian helpers, and IRQ primitives.
- The public device definition and enums from `ocs-aes.h`.
- The higher-level request management in `keembay-ocs-aes-core.c`.

## Integration Points
- Called only through the internal OCS AES helper interface, not directly by generic Crypto API consumers.
- Encodes hardware-specific timing behavior for CCM decrypt and tag handling that the core driver depends on.

## Risks
- This code is almost entirely hardware sequencing. Register-order mistakes or missed waits can produce subtle data corruption rather than clean failures.
- GCM/CCM paths have strict assumptions about IV and tag formatting; violating them returns errors or worse, wrong authentication results.
- DMA descriptor generation and interrupt error handling are security- and correctness-critical because the upper layer assumes the helper is authoritative.

## Test/Build Signals
- Built into the composite AES/SM4 module when `CONFIG_CRYPTO_DEV_KEEMBAY_OCS_AES_SM4` is enabled.
- Functional signals are correct encryption/decryption/tag results across all enabled modes and correct propagation of DMA/IRQ errors to the core driver.
- Mode-specific regression testing should emphasize zero-length payloads, AAD-only AEAD requests, CTS partial-tail cases, and CTR IV rollover behavior.
