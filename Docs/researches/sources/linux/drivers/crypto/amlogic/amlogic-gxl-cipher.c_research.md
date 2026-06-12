# Research: sources/linux/drivers/crypto/amlogic/amlogic-gxl-cipher.c

## Purpose
Implements AES ECB/CBC skcipher offload for the Amlogic GXL cryptographic block. It screens requests for hardware suitability, formats the hardware descriptor list including key and IV descriptors, handles CBC IV preservation/update, and falls back to a software skcipher when constraints are not met.

## Important APIs/Data Structures
- `meson_cipher_need_fallback()`: rejects zero-length requests, mismatched SG layouts, excessive descriptor count, non-block-multiple segments, or unaligned SG offsets.
- `meson_cipher()`: main descriptor builder and submit path.
- `struct meson_desc`: hardware descriptor entries for key/IV setup and payload processing.
- `struct meson_cipher_tfm_ctx`: stores key material, key mode, owning device, and fallback TFM.
- `meson_cipher_init()/exit()` and `meson_aes_setkey()`: TFM lifecycle and key selection.

## Control Flow
Encrypt/decrypt entry points set request direction, select fallback or hardware, choose a flow, and queue the request to that flow's crypto engine. The engine callback runs `meson_cipher()`, which allocates a DMA-safe key/IV staging buffer, copies key and IV into hardware-expected slots, maps that staging buffer, maps payload SGs, emits descriptor entries for key material followed by one descriptor per SG segment, starts the chosen flow by writing the descriptor-list base, waits for IRQ completion, unmaps everything, and updates the caller IV from either the source tail (decrypt backup) or destination tail (encrypt).

## Dependencies
Relies on `amlogic-gxl.h` for descriptor and device definitions, the flow/IRQ setup in `amlogic-gxl-core.c`, Crypto API skcipher helpers, DMA mapping, scatterwalk, and the software fallback transform allocated at TFM init.

## Integration Points
- Registered by the core file as `cbc(aes)` and `ecb(aes)`.
- Uses per-flow descriptor rings allocated in the core file.
- Debug fallback and request counters feed the optional debugfs stats page.

## Risks
Descriptor construction is done manually and assumes fixed key/IV descriptor placement before payload descriptors. The fallback gate is intentionally strict because the hardware wants source and destination SG lists to match; relaxing it would risk silent corruption. CBC IV handling depends on correct extraction of the last ciphertext block, so edge cases around short or malformed requests are security-sensitive.

## Test/Build Signals
The most useful signals are whether requests stay on hardware, whether IVs are updated correctly after encrypt/decrypt, and whether multi-SG requests complete without fallback. Build-time correctness depends on matching `MAXDESC` and struct layouts from the shared header. Debug builds expose total request and fallback counts for quick smoke validation.
