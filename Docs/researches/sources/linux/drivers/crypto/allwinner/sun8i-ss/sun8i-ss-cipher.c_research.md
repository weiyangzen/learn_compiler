# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-cipher.c

## Purpose
Implements AES and 3DES skcipher support for the older Allwinner SecuritySystem engine. It performs strict fallback screening, prepares per-SG register-driven operations, handles CBC IV chaining manually across SG boundaries, and uses one crypto-engine lane per flow.

## Important APIs/Data Structures
- `sun8i_ss_need_fallback()`: rejects zero or misaligned lengths, incompatible SG layouts, and mismatched source/destination segmentation.
- `sun8i_ss_setup_ivs()`: precomputes DMA-mapped IV snapshots for CBC decrypt and the initial encrypt IV.
- `sun8i_ss_cipher()`: DMA-maps key, IVs, and SGs; fills request context arrays; and invokes `sun8i_ss_run_task()`.
- `struct sun8i_cipher_req_ctx`: stores SG descriptor metadata, mapped IV addresses, selected method/mode, and fallback request.
- `sun8i_ss_cipher_init()/exit()` and `sun8i_ss_aes_setkey()/sun8i_ss_des3_setkey()`: TFM lifecycle and key management.

## Control Flow
Encrypt/decrypt entry points zero the request context, set direction, decide between fallback and hardware, choose a flow with `sun8i_ss_get_engine_number()`, and queue the request to the per-flow crypto engine. The engine callback executes `sun8i_ss_cipher()`, which maps key and IV state, maps source and destination SGs, builds per-segment register programming data, and asks `sun8i_ss_run_task()` from the core file to process each SG chunk serially. After completion it unmaps DMA state and updates the caller IV from either the backed-up ciphertext tail (decrypt) or final destination tail (encrypt).

## Dependencies
Uses the shared data structures and register definitions in `sun8i-ss.h`, the per-flow execution logic in `sun8i-ss-core.c`, Crypto API skcipher helpers, scatterwalk utilities for IV extraction, DMA mapping, and runtime PM managed at TFM lifetime.

## Integration Points
- Registered through `sun8i-ss-core.c` for `cbc(aes)`, `ecb(aes)`, `cbc(des3_ede)`, and `ecb(des3_ede)`.
- Depends on the core file's flow engines and interrupt-driven completion.
- Debug fallback counters are exposed via the core debugfs stats view.

## Risks
The hardware requires source and destination SGs to match exactly, which is unusual and easy for callers to violate. CBC IV handling is split between request setup and post-processing, so SG-boundary mistakes can corrupt chaining subtly. The code maps a variable number of IV buffers and stores them in per-flow scratch space, making cleanup correctness important under partial failures.

## Test/Build Signals
Hardware use versus fallback is the key runtime signal; debugfs reports both request and fallback counts. Build-time linkage comes from the base `sun8i-ss.o` composition in the Makefile. Validation should cover in-place and out-of-place CBC/ECB requests, multiple SG segments, and IV rollover behavior across decrypt/encrypt paths.
