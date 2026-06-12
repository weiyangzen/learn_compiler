# Research: sources/linux/arch/x86/crypto/serpent-avx.h

## Purpose
This header defines the public interface for the AVX 8-way Serpent implementation so that glue modules can call the shared assembly routines without duplicating prototypes or width constants.

## Important APIs and Data Structures
- `#define SERPENT_PARALLEL_BLOCKS 8` establishes the common AVX granularity.
- Prototypes:
  - `serpent_ecb_enc_8way_avx`
  - `serpent_ecb_dec_8way_avx`
  - `serpent_cbc_dec_8way_avx`
- Includes `crypto/b128ops.h`, `crypto/serpent.h`, and `linux/types.h`.
- Forward declares `struct crypto_skcipher`.

## Control Flow
- There is no runtime logic; the header’s role is compile-time contract definition.
- Width-specific glue files use `SERPENT_PARALLEL_BLOCKS` to decide when to enter the AVX path or to sequence AVX2-to-AVX fallbacks.

## Dependencies
- Depends on the generic Serpent context definition from `crypto/serpent.h`.
- Depends on the matching assembly file to actually provide the declared symbols.

## Integration Points
- Included by `serpent_avx_glue.c` and `serpent_avx2_glue.c`.
- Serves as the stable ABI between C skcipher wrappers and the 8-way AVX assembly implementation.

## Risks
- If the constant or prototypes drift from the assembly implementation, the breakage will show up only at compile/link time or through incorrect bulk-width assumptions.
- The forward declaration of `struct crypto_skcipher` suggests the header is intentionally minimal; adding more dependencies here would broaden rebuild impact.

## Test/Build Signals
- Build success is the main signal: glue code must compile and link against the declared symbols.
- Functional testing is indirect through the consuming glue modules’ ECB/CBC operations.
