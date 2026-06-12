# Research: sources/linux/drivers/crypto/rockchip/rk3288_crypto.h

## Purpose
Defines the Rockchip RK3288/RK3328/RK3399 crypto engine register map, device/context structures, algorithm descriptor wrapper type, and external algorithm symbols shared across the Rockchip crypto driver files.

## Important APIs/Data Structures
- Extensive register and bit macros for interrupt, control, DMA, AES, TDES, and HASH blocks.
- `struct rockchip_ip`: global list/debugfs container for crypto instances.
- `struct rk_variant` / `struct rk_clks`: SoC clock expectations.
- `struct rk_crypto_info`: live device state with clocks, reset control, MMIO base, IRQ, engine, completion, and counters.
- Hash-related:
  - `struct rk_ahash_ctx`
  - `struct rk_ahash_rctx`
- Cipher-related:
  - `struct rk_cipher_ctx`
  - `struct rk_cipher_rctx`
- `struct rk_crypto_tmp`: wrapper that pairs a concrete engine algorithm object with driver-wide statistics and owning device.
- External algorithm objects such as `rk_ahash_sha1`, `rk_ecb_aes_alg`, etc.

## Control Flow
- Core and algorithm files use the register macros here to flush blocks, start DMA, choose hash/cipher mode, and read result words.
- `rk_crypto_tmp` objects are defined in algorithm source files and then registered/unregistered by `rk3288_crypto.c`.
- `get_rk_crypto()` returns a round-robin selected device from the global list for algorithm code.

## Dependencies
- Includes crypto engine, internal DES/hash/skcipher headers, DMA mapping, PM runtime, interrupt, and scatterlist support.
- Depends on a separate skcipher source file for some extern symbols not in this work item.

## Integration Points
- Shared by `rk3288_crypto.c` and `rk3288_crypto_ahash.c`, and by the unlisted skcipher implementation file.
- Serves as the contract between the core probe code and per-algorithm engine callbacks.

## Risks
- Header centralizes both hardware register semantics and algorithm object declarations; mistakes propagate widely.
- Several request structs rely on fallback request objects being the final member for request-size calculations.
- External declarations mean link correctness depends on all expected object files being built together.

## Test/Build Signals
- Build signal is successful compilation and linkage across core, ahash, and skcipher objects.
- Runtime signal is proper interrupt decoding, PM operation, and algorithm statistics reporting via debugfs.
