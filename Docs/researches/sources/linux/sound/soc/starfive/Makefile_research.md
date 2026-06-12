# Research: sources/linux/sound/soc/starfive/Makefile

## Purpose
This Makefile maps StarFive ASoC Kconfig symbols to their driver object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_SND_SOC_JH7110_PWMDAC) += jh7110_pwmdac.o`
- `obj-$(CONFIG_SND_SOC_JH7110_TDM) += jh7110_tdm.o`

## Control Flow
The kernel build system includes each object when its matching tristate symbol is `y` or `m`. No composite objects or shared library objects are defined; each source file builds as an independent platform driver.

## Dependencies
The dependency logic lives in `Kconfig`; this file only consumes the resolved config values.

## Integration Points
It connects `sources/linux/sound/soc/starfive/Kconfig` to the actual C drivers. Module names follow the object names unless linked built-in.

## Risks
There is no shared object for common StarFive helpers, so any future cross-driver utility would need Makefile updates. A missing Kconfig selection directly omits the corresponding driver.

## Test/Build Signals
Build with `CONFIG_SND_SOC_JH7110_PWMDAC=m` and `CONFIG_SND_SOC_JH7110_TDM=m` should produce `jh7110_pwmdac.ko` and `jh7110_tdm.ko` or equivalent built-in objects when set to `y`.
