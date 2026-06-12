# Research: sources/linux/drivers/crypto/caam/Kconfig

## Purpose
`drivers/crypto/caam/Kconfig` is the configuration surface for the Freescale/NXP CAAM driver family. It controls which CAAM backends, Crypto API integrations, queue/job-ring paths, RNG/PKC features, blob support, and DPAA2 support are built.

## Important APIs/data structures
- Top-level symbols:
  - `CRYPTO_DEV_FSL_CAAM_COMMON`
  - `CRYPTO_DEV_FSL_CAAM_CRYPTO_API_DESC`
  - `CRYPTO_DEV_FSL_CAAM_AHASH_API_DESC`
  - `CRYPTO_DEV_FSL_CAAM`
- Job-ring and tuning symbols:
  - `CRYPTO_DEV_FSL_CAAM_JR`
  - `CRYPTO_DEV_FSL_CAAM_RINGSIZE`
  - `CRYPTO_DEV_FSL_CAAM_INTC`
  - `CRYPTO_DEV_FSL_CAAM_INTC_COUNT_THLD`
  - `CRYPTO_DEV_FSL_CAAM_INTC_TIME_THLD`
- Crypto feature symbols:
  - `CRYPTO_DEV_FSL_CAAM_CRYPTO_API`
  - `CRYPTO_DEV_FSL_CAAM_CRYPTO_API_QI`
  - `CRYPTO_DEV_FSL_CAAM_AHASH_API`
  - `CRYPTO_DEV_FSL_CAAM_PKC_API`
  - `CRYPTO_DEV_FSL_CAAM_RNG_API`
  - `CRYPTO_DEV_FSL_CAAM_PRNG_API`
  - `CRYPTO_DEV_FSL_CAAM_BLOB_GEN`
  - `CRYPTO_DEV_FSL_CAAM_RNG_TEST`
  - `CRYPTO_DEV_FSL_DPAA2_CAAM`
- The file encodes dependency and `select` relationships rather than C APIs.

## Control flow
Kconfig control flow is hierarchical. Enabling `CRYPTO_DEV_FSL_CAAM` brings in the controller/backend side and opens the nested CAAM menu. Within that, enabling `CRYPTO_DEV_FSL_CAAM_JR` exposes the job-ring backend and all features that depend on job submission through it. Feature booleans such as `CRYPTO_DEV_FSL_CAAM_CRYPTO_API` and `CRYPTO_DEV_FSL_CAAM_AHASH_API` then select required Crypto API symbols and descriptor helper objects, which in turn determine whether files like `caamalg.c`, `caamhash.c`, and `blob_gen.c` are built by the Makefile.

The DPAA2 driver is configured outside the main CAAM `if` block because it is an alternate integration path built around `FSL_MC_DPIO` and `NETDEVICES`.

## Dependencies
- Architecture/platform symbols such as `FSL_SOC`, `ARCH_MXC`, `ARCH_LAYERSCAPE`, `COMPILE_TEST`, `FSL_DPAA`, `NET`, `FSL_MC_DPIO`, and `NETDEVICES`.
- Crypto framework symbols selected transitively, including `CRYPTO_AEAD`, `CRYPTO_AUTHENC`, `CRYPTO_SKCIPHER`, `CRYPTO_HASH`, `CRYPTO_RSA`, `CRYPTO_RNG`, `CRYPTO_XTS`, and `HW_RANDOM`.

## Integration points
- Drives object selection in `drivers/crypto/caam/Makefile`.
- Gates whether `caamalg.c` is compiled through `CRYPTO_DEV_FSL_CAAM_CRYPTO_API`.
- Controls whether `blob_gen.c` is linked via the hidden `CRYPTO_DEV_FSL_CAAM_BLOB_GEN` symbol.
- Exposes tuning knobs for the job-ring runtime behavior used by the CAAM algorithm and RNG paths.

## Risks
- Several features default to `y` once CAAM job-ring support is enabled, so integrators may end up building more crypto functionality than intended unless they review the submenu carefully.
- `CRYPTO_DEV_FSL_CAAM_BLOB_GEN` has no prompt, so it can only be enabled indirectly; that is easy to overlook during build/debug work.
- The queue-interface backend and job-ring backend have overlapping goals but different performance assumptions, so incorrect platform selection can cause confusion rather than compile failure.

## Test/build signals
- This file is the authoritative source for whether `caamalg.o`, `blob_gen.o`, and related objects appear in the build.
- Numeric range constraints for ring size and interrupt coalescing settings provide immediate config-time validation.
- Help text explicitly documents major runtime expectations, such as RNG self-test duration and queue-interface performance tradeoffs.
