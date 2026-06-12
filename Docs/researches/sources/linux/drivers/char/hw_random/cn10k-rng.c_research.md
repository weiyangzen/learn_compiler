# Research: sources/linux/drivers/char/hw_random/cn10k-rng.c

## Purpose
Implements the Marvell CN10K PF-side RNG backend, including SMC-assisted health-state reset and support for both legacy and extended TRNG register layouts.

## Important APIs/data structures
- `struct cn10k_rng { reg_base, ops, pdev, extended_trng_regs }`.
- Variant detection `cn10k_is_extended_trng_regs_supported()`.
- Health handling `check_rng_health()` and `reset_rng_health_state()`.
- Data path `cn10k_read_trng()` and `cn10k_rng_read()`.

## Control flow
- Probe maps PF registers, names the hwrng instance, determines whether extended TRNG registers are supported from subsystem/revision IDs, resets health state, and registers the hwrng.
- Each read first checks health status; on failure it issues a platform SMC to reset the EBG health state and errors if reset also fails.
- `cn10k_read_trng()` prefers the extended data/result registers when available; otherwise it reads the legacy random register and reconstructs a value if zero words suggest entropy starvation.
- `cn10k_rng_read()` copies data out in 64-bit chunks plus trailing bytes until the request is satisfied or the hardware stalls.

## Dependencies
- PCI, MMIO, Arm SMCCC, and hwrng registration.
- Platform SMC service `PLAT_OCTEONTX_RESET_RNG_EBG_HEALTH_STATE`.

## Integration points
- Exposes a PF hwrng directly, unlike the older Cavium PF/VF split.
- Health-reset coordination crosses from the driver into platform firmware via SMC.

## Risks
- Hardware-variant detection is tightly coupled to subsystem IDs/revisions.
- Legacy zero-value handling is heuristic and may mask real starvation behavior.
- Health check returns `-ENODEV` if `reg_base` is absent, so probe assumptions matter.

## Test/build signals
- Probe failures include hwrng registration issues.
- Runtime health failures produce explicit status/reset error logs.
- Healthy operation is sustained nonzero read throughput without health-reset churn.
