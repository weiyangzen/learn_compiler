# Research: sources/linux/arch/x86/crypto/aria_aesni_avx_glue.c

## Purpose
This file is the AVX/AES-NI ARIA skcipher glue layer. It wraps the 16-way assembly kernels, registers ECB and CTR algorithms, and optionally upgrades the selected assembly callbacks to GFNI variants when the CPU supports them.

## Important APIs/Data Structures
- Exported assembly hooks: `aria_aesni_avx_encrypt_16way`, `aria_aesni_avx_decrypt_16way`, `aria_aesni_avx_ctr_crypt_16way`, and GFNI equivalents.
- `struct aria_avx_request_ctx` holds a 16-way keystream buffer sized by `ARIA_AESNI_PARALLEL_BLOCK_SIZE`.
- `static struct aria_avx_ops aria_ops` stores the chosen 16-way callback set.
- Registered algorithms: `ecb(aria)` as `ecb-aria-avx` and `ctr(aria)` as `ctr-aria-avx`.

## Control Flow
- Module init checks `AVX`, `AES`, and `OSXSAVE`, verifies YMM state support, then fills `aria_ops` with either the plain AES-NI helpers or the GFNI-enhanced variants.
- ECB encrypt/decrypt walk requests in 16-block chunks and then fall back to scalar `aria_encrypt` / `aria_decrypt`.
- CTR encrypt processes full 16-block groups with vector code under `kernel_fpu_begin()`, then uses scalar block encryption and a final partial-block path for leftovers.
- `aria_avx_init_tfm` sizes request context storage for CTR-mode keystream caching.

## Dependencies
- Includes `crypto/aria.h`, `ecb_cbc_helpers.h`, and `aria-avx.h`.
- Uses generic ARIA context and scalar helpers from the broader crypto subsystem.
- Relies on CPU feature probing helpers such as `boot_cpu_has` and `cpu_has_xfeatures`.

## Integration Points
- Registers its algorithms through `crypto_register_skciphers`.
- Shares symbol names and parallel-width constants with the assembly file and common header.
- Provides the lower-width fallback that the AVX2 and AVX512 ARIA modules reuse through `struct aria_avx_ops`.

## Risks
- Correctness of CTR mode depends on the vector kernel and scalar fallback consuming and incrementing IV state identically.
- The module can silently switch to GFNI entry points at runtime; those symbol contracts must stay interchangeable.
- The request-walk helpers abstract away much of the loop logic, so width mismatches are easy to introduce if constants change.

## Test/Build Signals
- Driver priority `400` positions this implementation below AVX2/AVX512 but above generic code.
- Exporting the 16-way symbols is a build-time hint that other modules are expected to link against this object.
- The YMM xfeature check is an explicit signal that mere CPUID availability is not considered sufficient for safe use.
