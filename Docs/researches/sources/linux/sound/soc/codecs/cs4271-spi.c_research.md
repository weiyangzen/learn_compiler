# Research: sources/linux/sound/soc/codecs/cs4271-spi.c

## Purpose
This file is the SPI transport binding for the shared CS4271 ASoC codec core. It adapts the common regmap configuration to CS4271 SPI command framing and delegates codec setup to `cs4271_probe()`.

## Important APIs/Data Structures
- `cs4271_spi_probe()` copies `cs4271_regmap_config`, sets `reg_bits = 16`, `read_flag_mask = 0x21`, and `write_flag_mask = 0x20`, initializes a SPI regmap, and calls `cs4271_probe()`.
- `cs4271_spi_driver` binds the probe and optional OF match table `cs4271_dt_ids`.

## Control Flow
SPI probe creates a bus-local regmap configuration with SPI-specific address and command flag formatting, initializes the managed SPI regmap, and passes it to the shared core probe. Component registration, regulator/clock/reset handling, DAI ops, controls, and PM are all handled by `cs4271.c`.

## Dependencies
The file depends on Linux SPI, regmap, ASoC module infrastructure, and `cs4271.h` core exports.

## Integration Points
It is the SPI frontend for the transport-independent CS4271 codec driver. OF matching is shared with the I2C binding through `cs4271_dt_ids`.

## Risks
The SPI read/write flag masks and 16-bit register field are hardware-protocol critical; incorrect values would make every register access fail or hit wrong addresses. There is no explicit SPI device ID table, so matching is primarily through driver name and OF data depending on board registration.

## Test/Build Signals
Build success requires the shared CS4271 symbols to link. Runtime validation is successful SPI regmap initialization followed by common CS4271 component registration and working register sync/reset in the shared probe.
