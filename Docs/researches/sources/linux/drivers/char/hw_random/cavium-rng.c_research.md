# Research: sources/linux/drivers/char/hw_random/cavium-rng.c

## Purpose
Implements the Cavium ThunderX RNG physical-function driver whose main job is to enable the entropy hardware and expose a single SR-IOV virtual function for the VF hwrng driver.

## Important APIs/data structures
- `struct cavium_rng_pf { control_status }`.
- PF lifecycle: `cavium_rng_probe()` and `cavium_rng_remove()`.
- Control bits `THUNDERX_RNM_ENT_EN` and `THUNDERX_RNM_RNG_EN`.

## Control flow
- Probe allocates PF state, maps the control register BAR, enables the RNG and entropy source, and then enables one SR-IOV VF.
- If SR-IOV enable fails, it disables the RNG block again and returns the error.
- Remove disables SR-IOV first, then clears the control register to shut off the hardware.

## Dependencies
- PCI core, SR-IOV support, MMIO mapping, and the specific Thunder RNM device ID.

## Integration points
- Acts as the producer side for `cavium-rng-vf.c`; it does not register with `rng-core` directly.
- Hardware is only usable from Linux hwrng once the VF driver probes the created VF.

## Risks
- Single-VF assumption is hardcoded.
- Failure to keep PF and VF modules coordinated leaves hardware enabled but unused or VFs absent.

## Test/build signals
- Runtime signals are SR-IOV initialization errors and PF BAR mapping failures.
- Correct behavior is PF probe followed by VF enumeration and successful VF hwrng registration.
