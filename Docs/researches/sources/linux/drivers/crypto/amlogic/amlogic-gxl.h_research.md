# Research: sources/linux/drivers/crypto/amlogic/amlogic-gxl.h

## Purpose
Defines the shared constants, descriptor layout, per-flow/device structures, and cross-file prototypes for the Amlogic GXL crypto driver.

## Important APIs/Data Structures
- Key/mode constants such as `MODE_AES_128`, `MESON_OPMODE_CBC`, `DESC_LAST`, and `DESC_OWN`.
- `struct meson_desc`: the packed DMA descriptor format used by the hardware.
- `struct meson_flow`: one flow's `crypto_engine`, completion state, descriptor memory, and optional stats.
- `struct meson_dev`, `struct meson_cipher_req_ctx`, and `struct meson_cipher_tfm_ctx`: global device and per-request/TFM state.
- `struct meson_alg_template`: static registration wrapper shared with the core file.

## Control Flow
The header establishes the driver's execution model: the core file allocates `meson_flow` objects and descriptor arrays, while the cipher file fills `meson_desc` entries and uses request/TFM contexts declared here. The prototypes at the end define the narrow interface between the two source files.

## Dependencies
Includes Crypto API AES/engine/skcipher headers, scatterlist support, debugfs types, and kernel crypto basics. Both Amlogic source files in this work item depend on it.

## Integration Points
- Used by `amlogic-gxl-core.c` and `amlogic-gxl-cipher.c`.
- Supplies `cra_ctxsize` and request-size layout used in Crypto API registration.
- Houses conditional debug fields that are surfaced by the core debugfs file.

## Risks
Descriptor and context layouts are hardware-facing and request-size-sensitive. The fallback request embedded at the end of `struct meson_cipher_req_ctx` must remain there. `MAXFLOW` and `MAXDESC` are hard assumptions shared by IRQ handling, allocation, and fallback screening, so inconsistent edits would break the driver in non-obvious ways.

## Test/Build Signals
Correctness is reflected by both translation units compiling against the same struct definitions and by runtime descriptor processing succeeding. Debug-enabled builds additionally validate the stats fields declared here through the `gxl-crypto` debugfs output.
