# Research: sources/linux/sound/soc/cirrus/ep93xx-pcm.h

## Purpose
This header declares the EP93xx PCM platform registration helper shared by EP93xx ASoC drivers.

## Important APIs and Data Structures
The only API is `int devm_ep93xx_pcm_platform_register(struct device *dev);`. It is implemented in `ep93xx-pcm.c` and exported with GPL visibility.

## Control Flow
The header has no executable control flow. Including drivers call the declared helper during probe to register a DMAengine PCM platform for their device.

## Dependencies
The declaration uses `struct device`, which must be visible or forward-declarable to including C files through existing kernel headers. The include guard `__EP93XX_PCM_H__` prevents repeated declarations.

## Integration Points
`ep93xx-i2s.c` includes this header and calls the helper after registering the I2S component. The helper bridges controller drivers to the generic DMAengine PCM configuration in `ep93xx-pcm.c`.

## Risks
The header does not include `<linux/device.h>` or forward-declare `struct device`; it relies on includers already having suitable kernel headers. That is true for the listed I2S source but is a coupling to include order.

## Test and Build Signals
The relevant signal is successful compilation of files including this header and successful linkage against `ep93xx-pcm.c`. Any missing `struct device` declaration would surface as a compile-time warning or error in stricter build contexts.
