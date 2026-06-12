# Research: sources/linux/sound/soc/codecs/pcm512x.h

## Purpose
This header defines the PCM512x shared register map, bitfield constants, and exported core interfaces used by the PCM512x I2C/SPI wrappers and shared core.

## Important APIs/data structures
- `PCM512x_VIRT_BASE`, `PCM512x_PAGE_LEN`, and `PCM512x_PAGE_BASE()` define paged virtual register addressing.
- Register macros cover reset, power, mute, PLL, DSP, GPIO, master mode, clock references, dividers, error detection, I2S format, DAC routing, DSP program, volume/mute controls, status registers, analog controls, CRAM, and flex registers.
- Bit masks cover reset, power-down/standby, digital mute, PLL enable/lock, de-emphasis, GPIO enables, clock output/provider mode, PLL/DAC reference selection, synchronization, sample-rate speed mode, error-detect bits, audio word length/format, automute, ramp controls, GPIO function selection, and gain fields.
- `pcm512x_probe()`, `pcm512x_remove()`, `pcm512x_regmap`, and `pcm512x_pm_ops` are declared for bus wrappers.

## Control flow
The header has no executable logic. It provides the constants that drive probe reset, DAI format programming, divider setup, mute handling, controls, and runtime PM in the core.

## Dependencies
It includes Linux PM and regmap headers and is consumed by `pcm512x.c`, `pcm512x-i2c.c`, and `pcm512x-spi.c`.

## Integration points
Bus wrappers use the exported core declarations. The core's regmap range configuration depends on the page and max-register macros. Machine-driver-visible behavior depends on bit masks for DAI format and clock provider mode.

## Risks
Paged-register constants must match the hardware and regmap range config exactly. GPIO/PLL reference masks are heavily used in clock routing, so errors can cause silent audio-clock failures. Public exported declarations must remain synchronized with the core implementation.

## Test/build signals
Build validates declaration availability for wrappers. Runtime validation appears through correct reset, volume/mute controls, clock routing, PLL/divider programming, and regmap page access.
