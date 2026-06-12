# Research: sources/linux/drivers/char/hw_random/npcm-rng.c

## Purpose
Provides a runtime-power-managed hwrng driver for Nuvoton NPCM SoCs. It enables the RNG, polls for per-byte validity, and exposes the stream through the generic `hwrng.read` path.

## Important APIs/Data Structures
- `struct npcm_rng`: MMIO base, `struct hwrng`, owning `device`, and clock-programming bits.
- `npcm_rng_init()` / `npcm_rng_cleanup()`: toggle `NPCM_RNG_ENABLE` while preserving SoC-specific clock setup.
- `npcm_rng_read()`: loops over requested bytes, polling `NPCM_RNG_DATA_VALID` and reading `NPCM_RNGD_REG`.
- PM callbacks `npcm_rng_runtime_suspend()` / `npcm_rng_runtime_resume()`.

## Control Flow
- Probe allocates state, maps registers, enables runtime PM, optionally wires `hwrng.init/cleanup` only for non-PM builds, programs mode register `NPCM_RNG_M1ROSEL`, and registers the hwrng device.
- On reads, the driver `pm_runtime_get_sync()`s the device, then either polls with `readb_poll_timeout()` when `wait` is true or exits early when no byte is ready.
- Runtime suspend disables the engine; runtime resume re-enables it using the stored DT-selected clock configuration.

## Dependencies
- Platform bus, device tree match data, runtime PM, MMIO polling helpers, and `hwrng`.
- DT compatibles supply `clkp` setup bits (`npcm750` vs `npcm845`).

## Integration Points
- OF compatibles: `nuvoton,npcm750-rng` and `nuvoton,npcm845-rng`.
- Registers through `devm_hwrng_register()` and relies on PM autosuspend to reduce idle cost.

## Risks
- `npcm_rng_read()` uses `pm_runtime_get_sync()` without checking a negative return value before accessing hardware.
- Per-byte polling can be slow for large requests.
- Remove explicitly calls `devm_hwrng_unregister()`, which is unusual with devm registration and worth auditing for double-unregister semantics in this tree version.

## Test/Build Signals
- Build depends on runtime PM support paths but also handles `!CONFIG_PM`.
- Healthy runtime behavior requires valid DT match data, successful autosuspend setup, and no timeout on `NPCM_RNG_DATA_VALID`.
