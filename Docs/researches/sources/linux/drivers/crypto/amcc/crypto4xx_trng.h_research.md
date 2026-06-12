# Research: sources/linux/drivers/crypto/amcc/crypto4xx_trng.h

## Purpose
Small feature-gating header for optional PPC4xx TRNG support. It declares real probe/remove hooks when hardware RNG support is enabled and provides inline no-op stubs otherwise.

## Important APIs/Data Structures
- `ppc4xx_trng_probe(struct crypto4xx_core_device *core_dev)`
- `ppc4xx_trng_remove(struct crypto4xx_core_device *core_dev)`
- Inline stub versions under `#else` for builds without `CONFIG_HW_RANDOM_PPC4XX`

## Control Flow
There is no runtime logic in the header beyond compile-time selection. The core driver can call TRNG probe/remove unconditionally because this header resolves those calls either to the real implementation or to no-op inlines.

## Dependencies
Depends on `struct crypto4xx_core_device` being visible from included core headers. Its behavior is driven entirely by `CONFIG_HW_RANDOM_PPC4XX`.

## Integration Points
- Included by `crypto4xx_core.c`.
- Must stay synchronized with the AMCC Makefile so that the real object is linked only when the real prototypes are enabled.

## Risks
The main risk is config mismatch with the object list or callers changing function signatures without updating both branches. Because the no-op path hides missing functionality at compile time, tests should explicitly cover both configurations.

## Test/Build Signals
Successful builds in both config states are the key signal. Runtime TRNG behavior depends on whether this header exposed the real hooks or the stubs.
