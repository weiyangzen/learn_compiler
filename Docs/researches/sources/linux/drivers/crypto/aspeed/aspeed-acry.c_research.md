# Research: sources/linux/drivers/crypto/aspeed/aspeed-acry.c

## Purpose
Implements the Aspeed AST2600 ACRY hardware RSA accelerator as a Linux `akcipher` driver. It binds the ACRY block to the crypto engine framework, marshals RSA operands into the device-specific SRAM/DMA layout, services the completion interrupt, and falls back to software when keys exceed the hardware limit.

## Important APIs/Data Structures
- `struct aspeed_acry_dev`: owns MMIO register mappings, SRAM window, DMA buffer, clock, AHBC regmap, crypto-engine instance, request pointer, tasklet, and the precomputed DRAM-to-SRAM index tables.
- `struct aspeed_acry_ctx`: per-transform RSA context with parsed `struct rsa_key`, copied modulus/exponents, encrypt/decrypt selector, hardware trigger callback, and fallback `crypto_akcipher`.
- `struct aspeed_acry_alg`: wraps the `akcipher_engine_alg` registration object with a back-pointer to the device.
- `aspeed_acry_handle_queue()`, `aspeed_acry_do_request()`, `aspeed_acry_complete()`: bridge Linux async requests into the crypto-engine scheduler and completion path.
- `aspeed_acry_rsa_sg_copy_to_buffer()` and `aspeed_acry_rsa_ctx_copy()`: convert scatterlist input plus RSA key material into the device’s reversed SRAM word/byte ordering.
- `aspeed_acry_rsa_trigger()` and `aspeed_acry_rsa_transfer()`: program DMA and key-length registers, toggle AHB/SRAM protection, trigger the engine, then read the result back from SRAM.
- `aspeed_acry_rsa_set_pub_key()`, `aspeed_acry_rsa_set_priv_key()`, `aspeed_acry_rsa_max_size()`, `aspeed_acry_rsa_init_tfm()`: crypto API entry points for key management and transform setup.

## Control Flow
Probe allocates `struct aspeed_acry_dev`, maps the register bank and SRAM window, requests the IRQ, enables the clock, looks up the AHBC regmap, starts a dedicated crypto engine, initializes the tasklet, precomputes SRAM mapping tables, allocates a coherent DMA buffer, and registers the RSA algorithm. Runtime requests enter via `aspeed_acry_rsa_enc()` or `aspeed_acry_rsa_dec()`, which set `ctx->enc`, select `aspeed_acry_rsa_trigger()`, and enqueue through `aspeed_acry_handle_queue()`. Oversized moduli bypass hardware through `aspeed_acry_do_fallback()`. Engine execution copies the source message, modulus, and exponent/private exponent into the DMA buffer, writes DMA base, key-length, and command registers, enables SRAM protection, and starts the RSA engine. The IRQ handler acks `ASPEED_ACRY_STATUS`, stops the engine, and schedules `aspeed_acry_done_task()`, which resumes into `aspeed_acry_rsa_transfer()`. Completion switches SRAM back to CPU access, disables ACRY protection, strips leading zeroes from the result SRAM image, copies the output into the destination scatterlist, clears the DMA buffer, and finalizes the async request.

## Dependencies
- Linux crypto engine and async akcipher frameworks: `crypto_transfer_akcipher_request_to_engine()`, `crypto_finalize_akcipher_request()`, `crypto_engine_alloc_init()`.
- RSA parsing and software fallback helpers from `crypto/internal/rsa.h`.
- DMA and scatterlist helpers such as `dmam_alloc_coherent()` and `scatterwalk_map_and_copy()`.
- Platform resources: MMIO, SRAM resource 1, IRQ, clock, and the `aspeed,ahbc` syscon regmap.
- AHBC protection register definitions embedded in this file for temporarily exposing the ACRY SRAM to the CPU.

## Integration Points
- Registers `cra_name = "rsa"` / `cra_driver_name = "aspeed-rsa"` into the kernel crypto API.
- Matches only `aspeed,ast2600-acry` device tree nodes.
- Shares crypto scheduling semantics with the generic crypto-engine subsystem rather than maintaining a private queue.
- Depends on Linux’s software RSA implementation both for key parsing and as a fallback transform when the modulus is larger than 4096 bits.

## Risks
- The DMA/SRAM layout translation is highly device-specific; mistakes in the mapping tables or copy loops would silently produce incorrect modular arithmetic.
- `aspeed_acry_rsa_trigger()` assumes key components were parsed and copied correctly; partial key setup leaves the request failing late with device-side errors.
- The remove path warns only indirectly about in-flight work; mishandled teardown around tasklets, engine state, or AHBC protection could expose freed memory or leave protection bits misconfigured.
- The hardware limit check is only based on modulus size, so malformed or edge-case key material still relies on lower-layer parsing and fallback behavior.

## Test/Build Signals
- Build-time signals are kernel compile coverage for crypto engine, syscon/regmap, and RSA akcipher interfaces.
- Runtime signals include successful probe log `Aspeed ACRY Accelerator successfully registered`, `/proc/crypto` registration of `aspeed-rsa`, and correct async RSA encrypt/decrypt operation on AST2600 hardware.
- Failure signals include parse-key errors, IRQs with no active request, or destination-length mismatch causing the `"RSA engine error!"` log.
