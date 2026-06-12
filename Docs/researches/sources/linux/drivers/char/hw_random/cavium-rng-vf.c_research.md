# Research: sources/linux/drivers/char/hw_random/cavium-rng-vf.c

## Purpose
Implements the user-facing Cavium/Marvell ThunderX OcteonTx RNG virtual-function backend, including PF health-register inspection for platforms that support it.

## Important APIs/data structures
- `struct cavium_rng { ops, result, pf_regbase, pdev, clock_rate, prev_error, prev_time }`.
- Health logic: `check_rng_health()`, `cavium_map_pf_regs()`, `rng_get_coprocessor_clkrate()`.
- Read path `cavium_rng_read()`.
- PCI glue `cavium_rng_probe_vf()` and `cavium_rng_remove_vf()`.

## Control flow
- VF probe maps BAR0 for result reads, builds a per-device hwrng name, optionally maps the PF CSR region for health status, then registers the hwrng.
- `read()` first runs health checks; if healthy it copies data directly from the result register in 64-bit chunks and trailing bytes.
- Health checking rejects startup failures and tries to detect persistent entropy failures by comparing health-error timestamps against prior samples.
- Remove unmaps the optional PF CSR region.

## Dependencies
- PCI driver framework, MMIO access, ARM arch timer, CPU model detection, and hwrng registration.
- Depends on the PF driver exposing a VF and, for some hardware, on locating the PF device separately.

## Integration points
- Pairs with `cavium-rng.c`, which enables SR-IOV and turns the hardware on.
- Uses device-specific health CSRs on the PF for better diagnostics.

## Risks
- Health heuristics rely on clock-rate inference and timer math that may be platform-sensitive.
- VF driver independently searches for the PF device; unusual enumeration could break health support.
- Short reads are not possible, but health failures become hard `-EIO`.

## Test/build signals
- Probe failures clearly report iomap or registration issues.
- Runtime health failures print startup or persistent HWRNG failure messages.
- Successful operation requires both PF enablement and VF probe.
