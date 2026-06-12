# Research: sources/linux/drivers/char/hw_random/ixp4xx-rng.c

## Purpose
Provides a minimal pseudo-random backend for Intel IXP45x/46x NPUs.

## Important APIs/data structures
- Static hwrng object `ixp4xx_rng_ops`.
- Single callback `ixp4xx_rng_data_read()`.
- Probe path `ixp4xx_rng_probe()`.

## Control flow
- Probe first rejects non-IXP46x-class CPUs, then maps the RNG resource, stores the base pointer in the static hwrng object, and registers it with the core.
- Reads simply return one 32-bit value from the mapped register.

## Dependencies
- IXP4xx CPU detection helpers, OF matching, raw MMIO access, and `devm_hwrng_register()`.

## Integration points
- OF compatible `intel,ixp46x-rng` is the only instantiation path.
- Uses the legacy `data_read` interface, so `rng-core` assumes data is always present.

## Risks
- Static `struct hwrng` means multiple instances would share state.
- No readiness or health checking exists; every read trusts the register value.

## Test/build signals
- Build signal: probe is gated by runtime CPU detection, so `COMPILE_TEST` builds can still succeed.
- Validation is successful probe on supported CPUs and plausible nonconstant 32-bit outputs.
