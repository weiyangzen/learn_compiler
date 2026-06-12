# Research: sources/linux/sound/soc/codecs/cs48l32-tables.c

## Purpose

`cs48l32-tables.c` contains CS48L32 register-table support used by the main CS48L32 SPI codec driver. It owns the revision-A register patch, regmap defaults, register readability/volatility/preciousness policies, and `devm_regmap_init_spi()` setup.

The file deliberately keeps table-heavy data out of `cs48l32.c`, leaving the main driver to handle runtime behavior while this file defines the register-map contract.

## Important APIs/Data Structures

- `cs48l32_reva_patch[]` is a small `struct reg_sequence` patch list applied after hardware identification.
- `cs48l32_apply_patch(struct cs48l32 *cs48l32)` registers that patch with regmap and reports failures through `dev_err_probe()`.
- `cs48l32_reg_default[]` seeds the regcache with reset/default values for GPIOs, clocks, sample rates, FLL, input blocks, ASPs, mixers, processing blocks, DSP SRAM controls, IRQ masks, and other codec registers.
- `cs48l32_readable_register()` whitelists valid register addresses and ranges, including DSP memory windows.
- `cs48l32_volatile_register()` marks hardware-changing registers and DSP memory/status ranges as non-cacheable volatile reads.
- `cs48l32_precious_register()` marks packed DSP memory as precious so debugfs or bulk regmap inspection will not issue illegal bus transactions.
- `cs48l32_regmap` configures a 32-bit big-endian register and value format, 32-bit padding, 4-byte stride, `REGCACHE_MAPLE`, max register, default cache, and policy callbacks.
- `cs48l32_create_regmap(struct spi_device *spi, struct cs48l32 *cs48l32)` initializes the SPI regmap and stores it in the shared core object.

## Control Flow

- During `cs48l32_spi_probe()` in the main driver, `cs48l32_create_regmap()` is called before any register access. It creates a regmap suitable for the device's SPI framing and caching rules.
- After reset, boot wait, and device ID checks, the main driver calls `cs48l32_apply_patch()` to register the revision patch against the regmap.
- Regmap uses the callbacks here throughout driver lifetime to decide whether a register can be read, whether cache can be used, and whether debugfs/cache operations must avoid touching sensitive packed memory ranges.

## Dependencies

- Linux regmap, regulator, device, array-size, and build-bug helpers.
- Public CS48L32 register definitions from `<sound/cs48l32_registers.h>` and core structures/prototypes from `cs48l32.h`.
- SPI device support is required because this file's exported regmap constructor is SPI-specific.

## Integration Points

- Exported within the driver build unit through header prototypes: `cs48l32_apply_patch()` and `cs48l32_create_regmap()` are consumed by `cs48l32.c`.
- The register defaults and access policies must match the register constants used by the ALSA controls, DAPM widgets, IRQ handler, FLL code, DSP code, and runtime PM cache sync in `cs48l32.c`.
- `REGCACHE_MAPLE` and the volatile/precious callbacks directly influence runtime suspend/resume behavior and debugfs safety.

## Risks

- Missing a readable register can make otherwise valid main-driver accesses fail through regmap.
- Marking a changing status register as cacheable can stale IRQ, boot, input-status, FLL, or DSP state.
- Packed DSP memory is marked precious because the bus bridge requires aligned block multiples; removing or narrowing this policy could let regmap debugfs trigger illegal transactions.
- Incorrect defaults can cause runtime resume cache sync to restore wrong hardware state.
- Patch entries are hard-coded raw addresses; applying the wrong patch to a future revision would be a hardware-behavior risk unless guarded by main-driver revision handling.

## Test/Build Signals

- Build signal: `cs48l32.c` must link against `cs48l32_apply_patch()` and `cs48l32_create_regmap()`.
- Probe signal: regmap allocation should succeed, then `cs48l32_apply_patch()` should complete without `Failed to apply patch`.
- Runtime PM signal: resume should successfully `regcache_sync()` using these defaults and volatile rules.
- Debug/test signal: regmap debugfs reads should avoid precious packed DSP memory and should not trigger illegal bus transactions.
