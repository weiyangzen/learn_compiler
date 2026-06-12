# Research: sources/linux/drivers/char/hw_random/pasemi-rng.c

## Purpose
Implements the PA Semi PWRficient on-chip RNG as a simple OF platform hwrng driver. It selects the raw RNG source, waits for valid data indication, and returns 32-bit words.

## Important APIs/Data Structures
- Global `struct hwrng pasemi_rng`.
- `pasemi_rng_data_present()`: polls `SDCRNG_CTL_FVLD_M` up to 20 times.
- `pasemi_rng_data_read()`: reads `SDCRNG_VAL_REG`.
- `pasemi_rng_init()` / `pasemi_rng_cleanup()`: program control bits to select and enable/disable the RNG path.

## Control Flow
- Probe maps the MMIO resource, stores it in the global `pasemi_rng.priv`, and registers the shared hwrng.
- Init toggles `SDCRNG_CTL_DR` while selecting the RRG source and key size option.
- Data reads use the `data_present`/`data_read` hwrng split: callers first wait for `FVLD`, then retrieve a 32-bit word.
- Cleanup clears CE/RE enable bits.

## Dependencies
- OF platform bus, little-endian MMIO helpers `in_le32/out_le32`, hwrng core.

## Integration Points
- OF compatibles `1682m-rng` and `pasemi,pwrficient-rng`.
- Uses a single global `hwrng`, so the file is structured around one active device.

## Risks
- Shared global registration object prevents clean multi-instance support.
- No quality value is advertised.
- Poll loop is fixed and short; slow hardware may just appear empty.

## Test/Build Signals
- Successful probe logs `Registering PA Semi RNG`.
- Runtime correctness depends on valid little-endian register semantics and the control word selecting the intended entropy source.
