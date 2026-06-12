# Research: sources/linux/drivers/char/hw_random/exynos-trng.c

## Purpose
Supports Exynos TRNG hardware in two modes: direct register access for older SoCs and secure-monitor mediated access for firmware-owned implementations like Exynos850.

## Important APIs/data structures
- `struct exynos_trng_dev { dev, mem, clk, pclk, rng, flags }`.
- Feature flag `EXYNOS_SMC`.
- Read backends `exynos_trng_do_read_reg()` and `exynos_trng_do_read_smc()`.
- Init backends `exynos_trng_init_reg()` and `exynos_trng_init_smc()`.
- PM hooks `exynos_trng_suspend()` / `resume()`.

## Control flow
- Probe allocates state, selects register or SMC mode from OF match data, runtime-resumes the device, enables clocks, then registers the hwrng.
- Register mode programs a clock divider, enables the generator, disables post-processing, and reads data by programming `FIFO_CTRL` then copying out up to eight 32-bit words from FIFO MMIO.
- SMC mode initializes firmware with `HWRNG_INIT` and reads by repeatedly issuing `HWRNG_GET_DATA`, consuming two 32-bit values from `res.a2/a3` per successful call.
- Suspend/remove send `HWRNG_EXIT` in SMC mode and drop runtime PM references; resume restores PM and reissues `HWRNG_RESUME` plus `HWRNG_INIT`.

## Dependencies
- Arm SMCCC for secure-monitor mode, clock framework, runtime PM, OF match data, and hwrng registration.

## Integration points
- Compatible strings choose between hardware-owned and firmware-owned implementations.
- Runtime PM and clock enables integrate with the broader Exynos power domain/clock tree.

## Risks
- The SMC path completely depends on boot firmware correctness and availability.
- Register mode disables post-processing intentionally to preserve raw hwrng semantics.
- Resume path can leave runtime PM references elevated if an SMC reinit fails mid-sequence.

## Test/build signals
- Probe errors clearly identify PM or clock acquisition failures.
- Firmware problems surface as SMC init/resume/read `-EIO` paths and the hint about loading LDFW.
- Successful validation is mode-appropriate probe plus reproducible multiword reads.
