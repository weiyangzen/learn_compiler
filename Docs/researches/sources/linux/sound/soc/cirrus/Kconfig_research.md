# Research: sources/linux/sound/soc/cirrus/Kconfig

## Purpose
This Kconfig fragment defines the Cirrus Logic EP93xx ASoC configuration menu. It gates the EP93xx base audio support, the EP93xx I2S controller, and an optional I2S underflow watchdog workaround.

## Important APIs and Data Structures
The primary symbols are `SND_EP93XX_SOC`, `SND_EP93XX_SOC_I2S`, and `SND_EP93XX_SOC_I2S_WATCHDOG`. `SND_EP93XX_SOC` is tristate, depends on `ARCH_EP93XX || COMPILE_TEST`, and selects `SND_SOC_GENERIC_DMAENGINE_PCM`. `SND_EP93XX_SOC_I2S` is tristate and depends on the base EP93xx symbol. `SND_EP93XX_SOC_I2S_WATCHDOG` is a bool available only when I2S support is enabled and defaults to `y`.

## Control Flow
Kconfig evaluation first exposes the "Cirrus Logic" menu, then allows the base EP93xx SoC audio symbol. If I2S support is selected, the nested watchdog option becomes visible. The watchdog help text documents a hardware underflow issue where the I2S state machine can shift the stream by one byte until I2S is disabled.

## Dependencies
The configuration depends on the architecture symbol `ARCH_EP93XX` or compile-test builds. The base symbol selects generic DMAengine PCM support, which matches `ep93xx-pcm.c` using `devm_snd_dmaengine_pcm_register()`. The watchdog option directly affects conditional code in `ep93xx-i2s.c`.

## Integration Points
`SND_EP93XX_SOC` feeds `sources/linux/sound/soc/cirrus/Makefile` to build `snd-soc-ep93xx.o` from `ep93xx-pcm.o`. `SND_EP93XX_SOC_I2S` builds `snd-soc-ep93xx-i2s.o` from `ep93xx-i2s.o`. `SND_EP93XX_SOC_I2S_WATCHDOG` controls whether the I2S driver requests an IRQ and enables transmit underflow interrupt recovery.

## Risks
The watchdog defaults to enabled because the source comments describe an undocumented hardware issue; disabling it may expose shifted playback after FIFO underflow. The base symbol selects generic DMAengine PCM, but platform DMA channel wiring must still be correct outside this fragment. Compile-test enables build coverage but cannot validate EP93xx-specific runtime behavior.

## Test and Build Signals
Build signals are `CONFIG_SND_EP93XX_SOC=y/m` compiling `ep93xx-pcm.c`, `CONFIG_SND_EP93XX_SOC_I2S=y/m` compiling `ep93xx-i2s.c`, and watchdog-enabled builds compiling IRQ recovery paths. Runtime signals include the I2S platform device probing with clocks, MMIO, and optional IRQ resources matching the selected configuration.
