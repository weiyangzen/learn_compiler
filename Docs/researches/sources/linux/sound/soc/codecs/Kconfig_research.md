# Research: sources/linux/sound/soc/codecs/Kconfig

## Purpose
This file is the ASoC codec-driver Kconfig catalog. It defines helper symbols, the "CODEC drivers" menu, a compile-test convenience symbol for enabling many codecs, and individual codec configuration symbols that drive source inclusion through the codecs Makefile.

## Important APIs and Data Structures
`SND_SOC_I2C_AND_SPI` is a tristate helper that resolves mixed I2C/SPI modularity constraints through ordered defaults. `SND_SOC_ALL_CODECS` is a tristate compile-test option that depends on `COMPILE_TEST` and uses many `imply` statements to request broad codec build coverage without forcing unmet dependencies.

Within the listed subset, `SND_SOC_88PM860X` is the direct symbol for the 88PM860x codec and depends on `MFD_88PM860X`. The file also defines a large set of codec-specific symbols with `depends on` and `select` relationships for bus support, regmap backends, shared libraries, firmware helpers, KUnit tests, SoundWire support, and codec families.

## Control Flow
Kconfig first evaluates the helper symbol, then enters the codec menu. Selecting `SND_SOC_ALL_CODECS` implies many individual codec symbols for compile testing. Individual codec symbols are then evaluated with their dependencies and selected helper libraries. The 88PM860x symbol is enabled only when the 88PM860x MFD core is available.

## Dependencies
Dependencies span kernel buses and subsystems: I2C, SPI, SoundWire, MFD cores, AC97, regmap backends, GPIOLIB, CRC helpers, firmware/DSP support, IIO, KUnit, and compile-test. For 88PM860x specifically, the only visible dependency in this file is `MFD_88PM860X`.

## Integration Points
The symbols defined here are consumed by `sources/linux/sound/soc/codecs/Makefile` through `obj-$(CONFIG_...)` lines. For 88PM860x, `CONFIG_SND_SOC_88PM860X` builds `snd-soc-88pm860x.o`, which contains `88pm860x-codec.o`. Machine drivers depend on these symbols to ensure codec DAIs are available.

## Risks
The file is large and ordering-sensitive in practice because helper and shared-library symbols must be available before dependent codec symbols. `imply` in `SND_SOC_ALL_CODECS` gives broad compile-test coverage but does not override unmet dependencies, so missing codec builds can still be expected. Symbol/Makefile drift is a key risk: adding or renaming a codec config without a matching object rule breaks build selection.

## Test and Build Signals
Kconfig test signals include `olddefconfig` or menuconfig resolving symbols without dependency warnings, `COMPILE_TEST` plus `SND_SOC_ALL_CODECS` enabling broad codec object coverage, and `CONFIG_SND_SOC_88PM860X` becoming selectable when `CONFIG_MFD_88PM860X` is set. Build signals are matching object inclusion in the codecs Makefile.
