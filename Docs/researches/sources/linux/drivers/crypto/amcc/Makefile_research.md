# Research: sources/linux/drivers/crypto/amcc/Makefile

## Purpose
Defines the AMCC PPC4xx crypto driver link composition. It always builds `crypto4xx_core.o` and `crypto4xx_alg.o` into `crypto4xx.o` when the main driver is enabled, and conditionally adds `crypto4xx_trng.o` when hardware RNG support is selected.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_PPC4XX) += crypto4xx.o`
- `crypto4xx-y := crypto4xx_core.o crypto4xx_alg.o`
- `crypto4xx-$(CONFIG_HW_RANDOM_PPC4XX) += crypto4xx_trng.o`

## Control Flow
There is no runtime flow here; the Makefile controls which subsystems exist in the final module. Core device management and algorithm registration always link in, while TRNG probing/removal becomes either real code or header inlines depending on the hardware RNG config.

## Dependencies
Depends on Kbuild and the Kconfig symbols for the PPC4xx crypto engine and optional hwrng support.

## Integration Points
- Must stay aligned with `crypto4xx_trng.h`, which provides stubbed inline functions when `CONFIG_HW_RANDOM_PPC4XX` is off.
- Directly determines whether `ppc4xx_trng_probe()` in `crypto4xx_core.c` resolves to the real implementation or the inline no-op.

## Risks
The main risk is build/config skew between object inclusion and header guards. Because `crypto4xx_core.c` unconditionally calls the TRNG probe/remove helpers, this Makefile and `crypto4xx_trng.h` must remain synchronized.

## Test/Build Signals
Successful builds with and without `CONFIG_HW_RANDOM_PPC4XX` validate the intended split. At runtime, TRNG registration logs should appear only in builds where this Makefile includes `crypto4xx_trng.o`.
