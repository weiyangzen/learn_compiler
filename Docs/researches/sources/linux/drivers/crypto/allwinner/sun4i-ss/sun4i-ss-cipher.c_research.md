# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-cipher.c

## Purpose
Implements skcipher support for the Allwinner sun4i Security System: AES, DES, and 3DES in ECB/CBC modes, with software fallback for unsupported request shapes.

## Important APIs/Data Structures
- `sun4i_ss_opti_poll()`: fast FIFO path for aligned scatterlists with word-sized chunks.
- `sun4i_ss_cipher_poll()`: generic FIFO path that can linearize partial words.
- `sun4i_ss_cipher_poll_fallback()`: delegates to software fallback tfms.
- Per-algorithm entrypoints like `sun4i_ss_cbc_aes_encrypt()` and `sun4i_ss_ecb_des3_decrypt()`.
- `sun4i_ss_cipher_init()/exit()` and key setup helpers `sun4i_ss_aes_setkey()`, `sun4i_ss_des_setkey()`, `sun4i_ss_des3_setkey()`.

## Control Flow
Algorithm-specific wrappers only populate `rctx->mode` and call the common poll path. The common path first rejects empty or malformed requests, optionally chooses the optimized word-aligned FIFO loop, or falls back to software when request lengths violate block-size rules. Hardware execution locks `ss->slock`, writes keys and IVs into MMIO registers, streams SG data through RX/TX FIFOs, preserves/updates IVs for CBC, and disables the engine on exit. TFM initialization allocates a fallback skcipher, sizes request context accordingly, and runtime-resumes the device.

## Dependencies
Depends on register definitions and context structures from `sun4i-ss.h`, the Linux skcipher API, scatterwalk/sg mapping iterators, runtime PM, and DES key validators.

## Integration Points
The algorithm templates in `sun4i-ss-core.c` register these callbacks with the crypto API. Requests share the device lock and PM lifecycle defined by the core file.

## Risks
The hardware path is alignment-sensitive and manually streams FIFOs, so SG edge cases are the main correctness risk. Fallback selection is selective: block-size violations fall back fully, while non-word SG shapes still use hardware with bounce buffers. IV handling for decrypt copies tail ciphertext before execution, so mistakes there would silently corrupt CBC chaining.

## Test/Build Signals
Active only when `CONFIG_CRYPTO_DEV_SUN4I_SS` is enabled. Debug builds increment per-algorithm request, optimized-path, fallback, and byte counters exposed through debugfs by the core file. Good coverage includes aligned versus unaligned SGs, zero-length requests, and all supported key sizes/modes.
