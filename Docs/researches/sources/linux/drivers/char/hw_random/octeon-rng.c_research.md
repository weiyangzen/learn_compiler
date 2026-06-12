# Research: sources/linux/drivers/char/hw_random/octeon-rng.c

## Purpose
Implements a straightforward platform hwrng driver for Cavium Octeon processors. It enables the entropy source and RNG block via CSR writes and returns 32-bit words from the result register.

## Important APIs/Data Structures
- `struct octeon_rng`: wraps `struct hwrng` plus MMIO pointers for control/status and result registers.
- `octeon_rng_init()` / `octeon_rng_cleanup()`: program `cvmx_rnm_ctl_status` CSR bits.
- `octeon_rng_data_read()`: `hwrng.data_read` callback using `cvmx_read64_uint32()`.
- `octeon_rng_probe()`: acquires two MMIO resources and registers the device.

## Control Flow
- Probe fetches separate resources for control/status and result windows, maps each, seeds a local `struct hwrng ops`, copies it into `rng->ops`, and registers it.
- `init` enables both entropy and RNG generation.
- `data_read` reads a single word from the result register on demand.
- `cleanup` clears the control CSR to disable the engine.

## Dependencies
- Octeon architecture headers: `asm/octeon/octeon.h` and `cvmx-rnm-defs.h`.
- Platform resources must expose two memory ranges.

## Integration Points
- Platform driver named `octeon_rng`.
- Integrates only with the kernel hwrng core; there is no OF/ACPI match table in this file.

## Risks
- Error returns from `devm_hwrng_register()` are collapsed to `-ENOENT`, losing fidelity.
- Assumes exact resource ordering and size; missing second resource prevents operation.
- No polling or readiness check before reading data, so correctness depends on hardware semantics.

## Test/Build Signals
- Successful probe logs `Octeon Random Number Generator`.
- Build requires Octeon-specific CSR support and platform resources with two MMIO entries.
