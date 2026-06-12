# Research: sources/linux/sound/soc/starfive/Kconfig

## Purpose
This Kconfig fragment declares StarFive ASoC driver options for JH7110 PWM-DAC and TDM controllers. It groups them under a `StarFive` menu that is available for StarFive builds or compile-test coverage when common clock support exists.

## Important APIs/Data Structures
- `config SND_SOC_JH7110_PWMDAC` enables the PWM-DAC DAI driver.
- `config SND_SOC_JH7110_TDM` enables the TDM DAI driver.
- Both options are tristate and select `SND_SOC_GENERIC_DMAENGINE_PCM`; PWM-DAC also selects `SND_SOC_SPDIF`.

## Control Flow
Kconfig selection determines whether the matching object files in the StarFive Makefile are built into the kernel, built as modules, or omitted. The enclosing menu applies shared dependencies `COMPILE_TEST || ARCH_STARFIVE` and `HAVE_CLK`.

## Dependencies
The entries depend on StarFive architecture or compile testing and on the common clock framework. The selected DMAengine PCM layer is required because both drivers register generic DMAengine PCM support instead of a private PCM engine.

## Integration Points
These symbols are consumed by `sources/linux/sound/soc/starfive/Makefile` to compile `jh7110_pwmdac.o` and `jh7110_tdm.o`. Device tree compatible strings in the C files bind the runtime platform devices after the symbols are enabled.

## Risks
The menu does not explicitly depend on `SND_SOC`; it relies on the surrounding ASoC Kconfig include context. Selecting `SND_SOC_SPDIF` for PWM-DAC should be reviewed against actual use because the driver itself is a playback PWM-DAC DAI, not a visible S/PDIF controller.

## Test/Build Signals
Useful signals are `allyesconfig`/`allmodconfig` builds with `ARCH_STARFIVE` and `COMPILE_TEST`, confirming both symbols build as modules and pull in generic DMAengine PCM support.
