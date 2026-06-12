# Research: sources/linux/sound/soc/sophgo/Kconfig

## Purpose
This Kconfig fragment defines Sophgo CV1800B/SG2002 ASoC driver options.

## Important APIs/Data Structures
The menu depends on `COMPILE_TEST || ARCH_SOPHGO`. Symbols are `SND_SOC_CV1800B_TDM`, `SND_SOC_CV1800B_ADC_CODEC`, and `SND_SOC_CV1800B_DAC_CODEC`. The TDM option depends on `SND_SOC && OF` and selects generic DMAengine PCM.

## Control Flow
There is no runtime flow. Kconfig selections control which Sophgo source files are compiled.

## Dependencies
The TDM driver requires OF and generic DMAengine PCM. Codec symbols depend on ASoC core and are intended for internal analog ADC/DAC blocks.

## Integration Points
The symbols map directly to `cv1800b-tdm.o`, `cv1800b-sound-adc.o`, and `cv1800b-sound-dac.o` in the local Makefile.

## Risks
Codec options lack explicit OF dependency even though the drivers match by Device Tree. Integrators must select compatible machine/simple-card wiring separately.

## Test/Build Signals
Build matrix should cover each symbol as built-in and module under `ARCH_SOPHGO` and `COMPILE_TEST`. Runtime signal is DT binding and ASoC card registration for the controller and codecs.
