# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce.h

## Purpose
This header is the contract surface for the sun8i-ce driver family. It defines register offsets, algorithm IDs, descriptor formats, per-flow and per-request contexts, variant capability tables, and the cross-file function prototypes used by core, cipher, hash, PRNG, and TRNG code.

## Important APIs/Data Structures
- Register and bitfield macros such as `CE_TDQ`, `CE_TLR`, `CE_ESR`, `CE_ERR_*`, and algorithm IDs for cipher/hash/RNG paths.
- `struct ce_variant`: captures per-SoC hardware differences including algorithm availability, clock names/rates, ESR layout, byte-vs-word length semantics, and word-addressed DMA quirks.
- `struct ce_task`: packed hardware task descriptor with source and destination SG arrays.
- `struct sun8i_ce_dev`, `struct sun8i_ce_flow`, and request/TFM context structs for cipher, hash, and RNG consumers.
- `desc_addr_val()` helpers: abstract the H616-style word-addressed descriptor requirement.

## Control Flow
The header itself does not execute logic, but it shapes the driver's runtime path: probe selects a `ce_variant`, request-formatting code fills `struct ce_task`, address helpers normalize DMA fields, and per-request contexts reserve space for fallback requests at the end of their structs. The function prototypes define the call graph boundaries between core scheduling and operation-specific formatting.

## Dependencies
Includes Crypto API headers for AES/DES/skcipher/hash/RNG support plus kernel debugfs and hw_random types. All sun8i-ce source files depend on this header for consistent descriptor layout and shared constants.

## Integration Points
- Consumed by `sun8i-ce-core.c`, `sun8i-ce-hash.c`, `sun8i-ce-prng.c`, `sun8i-ce-trng.c`, and the companion cipher file outside this work item.
- Its structs are sized into Crypto API `cra_ctxsize` and request-size calculations.
- Debug statistics fields are conditionally compiled here and rendered by the core debugfs implementation.

## Risks
This header is layout-critical. Any field reordering in `struct ce_task` or address helper change can break DMA descriptors silently. Variant flags such as `hash_t_dlen_in_bits` and `needs_word_addresses` are easy to misread and affect all request builders. Several request structs require fallback request objects to remain last, so cosmetic refactors can create memory corruption.

## Test/Build Signals
Build health shows up as cross-file type compatibility: wrong struct sizes or missing prototypes break many translation units. Runtime signals come from whether variant-specific flags produce working descriptors across H3/H5/H6/D1/H616 families. Debug builds surface the stats fields defined here through the core's debugfs output.
