# Research: sources/linux/drivers/crypto/starfive/jh7110-rsa.c

## Purpose
This file implements a StarFive JH7110 RSA accelerator driver for the Linux `akcipher` API. It exposes an `rsa` algorithm that offloads modular exponentiation to the JH7110 public-key engine for supported key sizes, while falling back to `rsa-generic` for larger moduli or when no hardware key is loaded.

## Important APIs/Data Structures
- `starfive_rsa_enc()` / `starfive_rsa_dec()`: public `akcipher` entry points. They validate key presence and output size, decide between hardware and fallback, and then invoke the hardware core.
- `starfive_rsa_enc_core()`: shared encrypt/decrypt path that copies source SG data into a contiguous request buffer, pads to word alignment, selects exponent `e` or `d`, launches the PKA sequence, copies the fixed-size result back to the destination SG, and resets the block.
- `starfive_rsa_cpu_start()`: software-driven square-and-multiply loop over the hardware PKA. It converts the input into Montgomery form, iterates exponent bits with `AARN`/`AERN` commands, reads the accumulator, and converts back from Montgomery form.
- `starfive_rsa_montgomery_form()`: helper that programs modulus/exponent registers and performs the PRE/ARN/AERN command sequences needed to move into or out of Montgomery representation.
- `starfive_rsa_set_pub_key()` / `starfive_rsa_set_priv_key()`: synchronize the fallback transform and the hardware key cache.
- `starfive_rsa_setkey()`: parses ASN.1 RSA keys via `rsa_parse_pub_key()` / `rsa_parse_priv_key()`, clears old key material, and loads modulus/exponents into the driver-private key structure if the modulus is within the hardware limit.
- `struct starfive_rsa_key`: private key cache referenced through `struct starfive_cryp_ctx`; this file uses fields `n`, `e`, `d`, `key_sz`, `e_bitlen`, `d_bitlen`, and transient `bitlen`.
- `struct akcipher_alg starfive_rsa`: the single registered algorithm descriptor.

## Control Flow
Algorithm initialization in `starfive_rsa_init_tfm()` locates a shared StarFive crypto device, allocates the `rsa-generic` fallback transform, and sizes request context storage. Key setup first programs the fallback transform, then parses the provided key into `struct rsa_key`, clears any existing hardware-side cache, and decides whether the modulus is small enough for the accelerator. If `raw_key.n_sz` is larger than `STARFIVE_RSA_MAX_KEYSZ + 1`, the function returns success without loading hardware key material, causing later operations to route to fallback.

For hardware-backed operations, `starfive_rsa_enc()` or `starfive_rsa_dec()` stores source and destination scatterlists plus input length in `ctx->rctx`, then calls `starfive_rsa_enc_core()`. That function resets the PKA control register, pads leading bytes so the operand is word-aligned, copies the request payload into `rctx->rsa_data`, selects public exponent `e` for encrypt or private exponent `d` for decrypt, and calls `starfive_rsa_start()`.

`starfive_rsa_start()` currently always dispatches to `starfive_rsa_cpu_start()`, which means the driver uses CPU-managed polling rather than an interrupt/DMA submission model. The modular exponentiation loop converts the message into Montgomery form, writes it into operand registers, scans exponent bits from high to low, issues a square command on every bit and a multiply command on set bits, waits for `PKA_DONE` after each step, then reads the result and converts it back from Montgomery form. The final contiguous output is copied back into the destination SG and the hardware is reset.

## Dependencies
- Linux `akcipher` API: `crypto_alloc_akcipher()`, `crypto_akcipher_encrypt()`, `crypto_akcipher_decrypt()`, `crypto_akcipher_set_pub_key()`, `crypto_akcipher_set_priv_key()`, `crypto_register_akcipher()`.
- Internal RSA helpers: `rsa_parse_pub_key()`, `rsa_parse_priv_key()`.
- Scatterlist helpers: `sg_copy_to_buffer()` and `sg_copy_buffer()`.
- Driver-private StarFive definitions from `jh7110-cryp.h`, including shared device/context/request structures, PKA control bitfields, `STARFIVE_RSA_MAX_KEYSZ`, and `starfive_cryp_find_dev()`.
- MMIO polling via `readl_relaxed_poll_timeout()` and direct register reads/writes.

## Integration Points
- Registers a single crypto algorithm named `rsa` with driver name `starfive-rsa` and high priority `3000`.
- Relies on a shared StarFive parent driver to own MMIO mapping, clock/reset enablement, and the device list used by `starfive_cryp_find_dev()`.
- Keeps the software fallback transform configured in parallel with hardware key parsing so unsupported sizes transparently continue to work through `rsa-generic`.
- Shares `struct starfive_cryp_ctx` and request storage conventions with the rest of the JH7110 crypto driver family.

## Risks
- Hardware acceleration is synchronous and fully polled; long exponentiations block until completion and can fail with `-ETIMEDOUT` at many points.
- Only modulus sizes aligned to 32 bits are accepted by `starfive_rsa_set_n()`. Nonconforming keys are rejected even if software fallback could theoretically handle them after parsing.
- Fallback selection is implicit: oversized keys make `setkey` succeed but leave `rsa_key.key_sz == 0`, so the runtime path silently uses `rsa-generic`.
- Source data is copied into a fixed request buffer `rctx->rsa_data`; correctness depends on that buffer being large enough in the shared request context definition.
- The implementation covers raw RSA modular exponentiation only. Padding schemes, signature encoding, and higher-level protocol checks are external responsibilities.

## Test/Build Signals
- Build integration is indirect through `starfive_rsa_register_algs()` / `starfive_rsa_unregister_algs()`.
- Good runtime signals are successful key parsing, correct `max_size()` behavior for both hardware-backed and fallback-only keys, and successful encrypt/decrypt round-trips for supported modulus sizes.
- Boundary testing matters for modulus sizes near `STARFIVE_RSA_MAX_KEYSZ`, non-word-aligned `n`, small exponents, and output buffers smaller than `key_sz`.
