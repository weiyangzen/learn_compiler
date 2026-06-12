# Research: sources/linux/sound/spi/Kconfig

## Purpose
Defines the ALSA SPI sound-device configuration menu and the Atmel AT73C213 DAC driver option, including the build-time target bitrate setting used by the driver.

## Important APIs/data structures
- `menuconfig SND_SPI` gates SPI-connected sound devices and depends on `SPI`.
- `config SND_AT73C213` enables the AT73C213 external DAC driver, depends on `ATMEL_SSC`, and selects `SND_PCM`.
- `config SND_AT73C213_TARGET_BITRATE` provides an integer target sample rate from 8000 to 50000 Hz, defaulting to 48000.

## Control flow
- When `SND_SPI` is enabled, the nested AT73C213 driver and bitrate options become visible.
- The bitrate value is compiled into `at73c213.c` through `CONFIG_SND_AT73C213_TARGET_BITRATE`.

## Dependencies
- Requires SPI framework support for the menu.
- The AT73C213 driver requires Atmel SSC support and ALSA PCM.

## Integration points
- `SND_AT73C213` drives the `obj-$(CONFIG_SND_AT73C213)` rule in `sources/linux/sound/spi/Makefile`.
- The help text identifies the module name as `snd-at73c213`.

## Risks
- The target bitrate is a compile-time knob, so one kernel build has one requested rate for all AT73C213 instances.
- Choosing an unreachable target still passes Kconfig range checks; the runtime divider search may fail if board clocks cannot match it.

## Test/build signals
- `CONFIG_SND_SPI=y` with `CONFIG_SND_AT73C213=m/y` should include the SPI driver build.
- Invalid target rates outside 8000-50000 should be rejected by Kconfig.
