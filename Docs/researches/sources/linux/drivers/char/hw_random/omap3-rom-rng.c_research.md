# Research: sources/linux/drivers/char/hw_random/omap3-rom-rng.c

## Purpose
Wraps the OMAP3 ROM-resident RNG service as a Linux hwrng device. Instead of driving registers directly, it calls a ROM function pointer supplied as platform data and coordinates that ROM service with a clock and runtime PM.

## Important APIs/Data Structures
- `struct omap_rom_rng`: holds the clock, owning device, `struct hwrng`, and ROM callback `rom_rng_call`.
- `omap3_rom_rng_read()`: runtime-PM-protected read that converts the output buffer to a physical address and asks ROM for 4 bytes of hardware RNG data.
- PM hooks `omap_rom_rng_runtime_suspend()` / `omap_rom_rng_runtime_resume()` use ROM reset/init opcodes.
- `omap_rom_rng_finish()`: devm cleanup action disabling autosuspend/PM usage.

## Control Flow
- Probe allocates state, selects the `read` implementation from match data, validates the ROM callback from `pdev->dev.platform_data`, acquires the `"ick"` clock, enables runtime PM autosuspend, and registers the hwrng.
- A read runtime-resumes the device, invokes `rom_rng_call(ptr, 4, RNG_GEN_HW)`, converts success to a 4-byte return, and autosuspends afterward.
- Resume enables the clock and initializes ROM RNG hardware with `RNG_GEN_PRNG_HW_INIT`; suspend resets the ROM RNG and disables the clock.

## Dependencies
- Platform bus, device tree match table, runtime PM, `virt_to_phys()`, platform-provided ROM callback, and named clock `"ick"`.

## Integration Points
- OF compatible `nokia,n900-rom-rng`.
- Exposes a quality-900 hwrng source while relying on external ROM firmware implementation.

## Risks
- The interface depends on a raw function pointer in `platform_data`; if absent or invalid the driver cannot operate.
- Read path assumes the destination buffer is suitable for `virt_to_phys()` and ROM DMA-like access.
- Only 4-byte reads are supported by the ROM interface as used here.

## Test/Build Signals
- Build success requires the platform to provide the ROM handler symbol indirectly at runtime.
- Probe errors clearly identify missing handler, null `rom_rng_call`, or missing clock.
