# Research: sources/linux/sound/soc/codecs/cs530x-i2c.c

## Purpose

`cs530x-i2c.c` is the I2C transport wrapper for the shared CS530x codec driver. It matches CS4282/CS4302/CS4304/CS4308/CS5302/CS5304/CS5308-compatible I2C devices, allocates shared private state, creates an I2C regmap, records the device type, and delegates the rest of initialization to `cs530x_probe()`.

## Important APIs/Data Structures

- `cs530x_of_match[]` maps OF compatible strings to enum-like device IDs: `CS4282`, `CS4302`, `CS4304`, `CS4308`, `CS5302`, `CS5304`, and `CS5308`.
- `cs530x_i2c_id[]` provides legacy I2C ID table entries for the same devices.
- `cs530x_i2c_probe()` allocates `struct cs530x_priv`, initializes `cs530x->regmap` with `devm_regmap_init_i2c(client, &cs530x_regmap_i2c)`, stores `devtype` from `i2c_get_match_data()`, stores `dev`, and calls `cs530x_probe(cs530x)`.
- `cs530x_i2c_driver` registers the driver name `cs530x`, OF match table, probe callback, and I2C ID table.
- Module metadata imports namespace `SND_SOC_CS530X`, indicating shared symbols are exported under that namespace by the core CS530x implementation.

## Control Flow

- Kernel I2C matching selects this driver through OF compatible data or the I2C ID table.
- Probe allocates private state with devm lifetime and binds it to the client using `i2c_set_clientdata()`.
- Regmap creation is the only bus-specific hardware setup in this file. Failure returns through `dev_err_probe()`.
- After `devtype` and `dev` are set, the shared codec probe takes over all device-specific initialization.

## Dependencies

- Linux I2C core, module support, device allocation, and regmap-I2C support.
- Shared CS530x header `cs530x.h`, including `struct cs530x_priv`, device type constants, `cs530x_regmap_i2c`, and `cs530x_probe()`.
- Device tree compatible strings must match the table entries for OF-based binding.

## Integration Points

- Provides the I2C bus entry point for the shared CS530x codec core.
- Device IDs and compatible strings must stay aligned with the shared driver's supported device type constants.
- The `MODULE_IMPORT_NS("SND_SOC_CS530X")` namespace must match exports from the common CS530x implementation.
- Userspace and ASoC integration are handled by the shared `cs530x_probe()` path, not this file.

## Risks

- If match data is missing or wrong, `devtype` will be wrong and the shared probe can configure the wrong device variant.
- The I2C regmap config must match the device's register framing; any mismatch belongs in the shared `cs530x_regmap_i2c` definition.
- This wrapper has no explicit remove path; cleanup relies on devm resources and whatever the shared core registered with devm or other managed lifetimes.
- Any compatible-string typo affects autoload/probe for that hardware variant.

## Test/Build Signals

- Build should resolve `cs530x_regmap_i2c` and `cs530x_probe()` from the shared CS530x core with namespace import satisfied.
- Probe success should allocate a regmap without `Failed to allocate register map` and then proceed into shared CS530x initialization.
- Binding tests should cover both OF compatible matching and I2C ID matching for all listed variants.
