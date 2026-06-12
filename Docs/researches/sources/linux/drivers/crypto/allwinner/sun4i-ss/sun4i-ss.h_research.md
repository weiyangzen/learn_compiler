# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/sun4i-ss.h

## Purpose
Central private header for the sun4i Security System driver. It defines register offsets, bitfields, common driver context structures, and cross-file function prototypes.

## Important APIs/Data Structures
- MMIO layout constants such as `SS_CTL`, `SS_KEY0..7`, `SS_IV0..3`, `SS_FCSR`, `SS_MD0..4`, `SS_RXFIFO`, and `SS_TXFIFO`
- Control bits for cipher mode, key size, direction, hashing, PRNG, FIFO status, and interrupts
- `struct ss_variant`: currently only the SHA1 endianness quirk
- `struct sun4i_ss_ctx`: device-wide state, clocks/reset, lock, buffers, seed, debugfs handles
- `struct sun4i_ss_alg_template`: polymorphic registration unit for skcipher/ahash/rng algorithms and debug stats
- `struct sun4i_tfm_ctx`, `struct sun4i_cipher_req_ctx`, `struct sun4i_req_ctx`: per-TFM and per-request state

## Control Flow
No runtime flow in the header. Its definitions govern how the cipher/hash/PRNG/core files program the hardware and share context.

## Dependencies
Depends on large parts of the crypto API, scatterlist support, PM runtime, and platform-resource types. It is intentionally broad because all `sun4i-ss` source files include it.

## Integration Points
Included by every `sun4i-ss` implementation file. The structures and constants here are the shared contract binding probe, algorithm registration, MMIO programming, and request handling together.

## Risks
This file is the single source of truth for hardware register programming, so bitfield mistakes propagate everywhere. Because the header also defines request/context layout, changes here can silently break ABI assumptions among the implementation files.

## Test/Build Signals
Primary signal is successful compilation of the whole `sun4i-ss` aggregate object. Runtime validation comes indirectly from all cipher/hash/PRNG operations using these register definitions and structures.
