# Research: sources/linux/drivers/crypto/atmel-sha-regs.h

## Purpose
Defines the register map and bitfields for the Atmel SHA accelerator, including algorithm selection, HMAC/UIHV support, interrupt bits, digest/data register arrays, and PDC DMA registers.

## Important APIs/Data Structures
- Register offsets: `SHA_CR`, `SHA_MR`, `SHA_ISR`, `SHA_IMR`, `SHA_MSR`, `SHA_BCR`, `SHA_REG_DIN(x)`, `SHA_REG_DIGEST(x)`, and `SHA_HW_VERSION`.
- Mode and feature bits: `SHA_MR_MODE_*`, `SHA_MR_ALGO_*`, `SHA_MR_HMAC`, `SHA_MR_DUALBUFF`, `SHA_CR_FIRST`, `SHA_CR_WUIHV`, `SHA_CR_WUIEHV`.
- Convenience algorithm flags such as `SHA_FLAGS_SHA1`, `SHA_FLAGS_HMAC_SHA256`, and `SHA_FLAGS_MODE_MASK`.
- Interrupt and underrun bits for polling and IRQ handling.
- PDC transfer registers `SHA_TPR`, `SHA_TCR`, `SHA_TNPR`, `SHA_TNCR`, `SHA_PTCR`, `SHA_PTSR`.

## Control Flow
This header is declarative only. The SHA driver uses these constants to reset and configure the accelerator, stream input blocks through CPU, PDC, or DMA paths, restore intermediate hash state through UIHV registers, and detect completion via interrupt status bits.

## Dependencies
- Included directly by `atmel-sha.c` and indirectly by `atmel-authenc.h`.
- Uses `GENMASK()` for the algorithm mask definition through transitive kernel headers.

## Integration Points
- Forms the hardware contract for standard hashing, HMAC acceleration, and the exported authenc helper path in the SHA driver.
- The `SHA_FLAGS_*` convenience aliases are shared across the SHA implementation and the AES authenc bridge.

## Risks
- Mis-specified mode or digest register constants would break both normal hashing and the more complex HMAC/authenc helper flows.
- The dual role of some constants as both register bitfields and higher-level mode flags means edits must preserve semantic equivalence across layers.

## Test/Build Signals
- Compile-time signals come from successful use of these macros by the SHA and authenc code.
- Runtime signals are indirect through correct interrupt behavior, digest generation, and HMAC/authenc sequencing.
