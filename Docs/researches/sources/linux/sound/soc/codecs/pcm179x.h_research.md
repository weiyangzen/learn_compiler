# Research: sources/linux/sound/soc/codecs/pcm179x.h

## Purpose
This header defines the shared interface between PCM179x bus wrappers and the common PCM179x codec implementation.

## Important APIs/Data Structures
It defines `PCM1792A_FORMATS` as 32, 24, and 16-bit little-endian PCM formats. It declares exported `pcm179x_regmap_config` and `pcm179x_common_init(struct device *dev, struct regmap *regmap)`.

## Control Flow
The header has no executable logic. It establishes the bus-wrapper sequence: create a regmap using the exported config, then call common init to register the ASoC component.

## Dependencies
The declarations require visibility of `struct device`, `struct regmap`, and ALSA PCM format bit macros from including files. The header uses an include guard to prevent repeated definitions.

## Integration Points
Both `pcm179x-i2c.c` and `pcm179x-spi.c` include this header. Any additional bus wrapper would use the same two exported items.

## Risks
There is no common exit declaration, so the shared implementation must remain devm-managed or add a new lifecycle API if asynchronous resources appear. The public format macro is named for PCM1792A even though the common driver is named PCM179x, which can be confusing when extending compatible coverage.

## Test/Build Signals
Successful compilation and linkage of the common, I2C, and SPI modules validate this header. Missing exports or prototype drift would surface as compiler or linker errors.
