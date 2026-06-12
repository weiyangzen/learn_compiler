# Research: sources/linux/sound/soc/codecs/cs530x-spi.c

## Purpose

`cs530x-spi.c` is the SPI transport wrapper for the shared CS530x codec driver. It matches CS4282/CS4302/CS4304/CS4308/CS5302/CS5304/CS5308-compatible SPI devices, allocates shared private state, creates an SPI regmap, records the device type, and delegates initialization to `cs530x_probe()`.

## Important APIs/Data Structures

- `cs530x_of_match[]` maps OF compatible strings to device type constants. It covers CS4282, CS4302, CS4304, CS4308, CS5302, CS5304, and an apparent CS5308 entry.
- `cs530x_spi_id[]` provides SPI ID table entries for the same variants.
- `cs530x_spi_probe()` allocates `struct cs530x_priv`, stores it with `spi_set_drvdata()`, initializes `cs530x->regmap` using `devm_regmap_init_spi(spi, &cs530x_regmap_spi)`, sets `devtype` from `spi_get_device_match_data()`, sets `dev`, and calls `cs530x_probe(cs530x)`.
- `cs530x_spi_driver` registers the driver name `cs530x`, OF match table, SPI ID table, and probe callback.
- Module metadata imports namespace `SND_SOC_CS530X` for shared-core symbols.

## Control Flow

- Kernel SPI matching selects this driver through OF compatible data or SPI ID.
- Probe allocates bus-agnostic private state with devm lifetime and binds it to the SPI device.
- SPI regmap initialization is the bus-specific setup step. On failure, the function logs the numeric error and returns it.
- Shared setup is delegated to `cs530x_probe()` after `devtype` and `dev` are initialized.

## Dependencies

- Linux SPI core, platform/device headers, module support, and regmap-SPI support.
- Shared CS530x header `cs530x.h`, including `struct cs530x_priv`, variant constants, `cs530x_regmap_spi`, and `cs530x_probe()`.
- Device tree compatible strings and SPI ID names must align with board descriptions and modalias loading.

## Integration Points

- Provides the SPI bus entry point for the shared CS530x codec core.
- Shares the driver name `cs530x` with the I2C wrapper, but in the SPI driver namespace.
- `MODULE_IMPORT_NS("SND_SOC_CS530X")` links this bus wrapper to namespaced exports from the common implementation.
- The shared probe owns ASoC component registration and user-visible codec behavior.

## Risks

- The OF table's final entry uses `.compatible = "cirrus,cs5304"` with `.data = (void *)CS5308`; this looks inconsistent with the I2C table and the SPI ID table's `"cs5308"` entry. If intentional it needs explanation; if not, CS5308 OF devices may fail to match while a duplicate CS5304 compatible maps to the wrong variant depending on match order.
- A missing match-data path would produce an invalid `devtype` for the shared probe.
- Regmap format correctness is entirely dependent on `cs530x_regmap_spi`.
- No explicit remove callback is present; resource cleanup depends on devm/shared-core lifetime choices.

## Test/Build Signals

- Build should resolve `cs530x_regmap_spi` and `cs530x_probe()` with the `SND_SOC_CS530X` namespace import.
- Probe success should allocate the SPI regmap without `Failed to allocate register map` and then enter shared CS530x initialization.
- Binding tests should verify OF matching for every compatible string, especially CS5308 due to the suspicious duplicate CS5304 entry, plus SPI ID matching for all listed variants.
