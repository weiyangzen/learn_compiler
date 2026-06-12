# Research: sources/linux/drivers/char/hw_random/hisi-rng.c

## Purpose
Implements a compact HiSilicon RNG backend that seeds the block from the kernel RNG and optionally selects ring-oscillator reseeding.

## Important APIs/data structures
- `struct hisi_rng { base, rng }`.
- Module parameter `seed_sel`.
- Callbacks `hisi_rng_init()`, `hisi_rng_cleanup()`, `hisi_rng_read()`.
- Probe path `hisi_rng_probe()`.

## Control flow
- Probe maps registers, fills in hwrng callbacks, and registers the device.
- `init()` gets a kernel-random seed, writes it into the seed register, chooses default LFSR reseeding or ring-oscillator reseeding based on `seed_sel`, and enables the block.
- `read()` returns a single 32-bit word from `RNG_RAN_NUM`.
- `cleanup()` clears the control register to disable the hardware.

## Dependencies
- Platform MMIO access, kernel RNG seeding via `get_random_bytes()`, OF matching, and `devm_hwrng_register()`.

## Integration points
- Device tree compatibles cover HiSilicon HIP04 and HIP05.
- Seeding explicitly mixes the generic random subsystem into the hardware block’s startup state.

## Risks
- Read path performs no readiness check and assumes the hardware always has a word available.
- Module parameter changes the entropy source policy globally for the device.

## Test/build signals
- Probe failure logs only registration issues.
- Practical validation is successful init plus plausible word reads in both seed modes.
