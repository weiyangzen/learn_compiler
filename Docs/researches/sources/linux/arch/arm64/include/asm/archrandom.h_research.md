# Research: sources/linux/arch/arm64/include/asm/archrandom.h

## Purpose
This header implements arm64 architecture random-number helpers used by the generic kernel RNG interfaces. It wraps both the architectural RNDR/RNDRRS instructions and the SMCCC TRNG service when present.

## Important APIs/Data Structures
- `smccc_trng_available` is an external capability flag used by the seed path.
- `smccc_probe_trng` probes the firmware TRNG interface version.
- Low-level instruction wrappers are `__arm64_rndr` and `__arm64_rndrrs`.
- Public helpers are `arch_get_random_longs`, `arch_get_random_seed_longs`, and `__early_cpu_has_rndr`.

## Control Flow
- `__cpu_has_rng` chooses between per-CPU capability state during early boot and the normal alternative-patched capability query later.
- `arch_get_random_longs` returns one machine word only when the CPU has architectural RNG support and an RNDR read succeeds.
- `arch_get_random_seed_longs` prefers the SMCCC TRNG interface and can return up to three 64-bit values from one call; if unavailable, it falls back to a single RNDRRS read.
- `smccc_probe_trng` checks the SMCCC TRNG version and rejects negative firmware status codes.

## Dependencies
- Uses SMCCC interfaces, capability helpers, and direct sysreg encodings for `RNDR_EL0` and `RNDRRS_EL0`.
- Depends on the alternative framework via `alternative_has_cap_unlikely`.

## Integration Points
- Implements the architecture hooks consumed by the generic random subsystem.
- Bridges firmware-provided entropy and CPU-provided pseudorandom output into one arm64 interface.
- The early-boot helper supports capability probing before the full cpufeature framework is online.

## Risks
- The seed helper intentionally treats RNDRRS as a weaker fallback than a true TRNG, so callers expecting hardware-entropy semantics rely on the SMCCC path being available.
- Early-boot capability handling must avoid races with feature finalization, hence the special-case logic in `__cpu_has_rng`.
- Firmware TRNG return-code interpretation must stay aligned with the SMCCC specification.

## Test/Build Signals
- Build validation is mostly header inclusion and sysreg encoding correctness.
- Runtime signals include successful RNG reads on capable CPUs and correct fallback behavior when firmware TRNG is absent.
- Entropy quality is not validated here; correctness testing is interface- and availability-focused.
