# Research: sources/linux/sound/soc/pxa/Makefile

## Purpose
This Makefile maps PXA and MMP ASoC Kconfig symbols to Kbuild module objects.

## Important APIs/data structures
It defines object groups for `pxa2xx-pcm.o`, `pxa2xx-ac97.o`, `pxa2xx-i2s.o`, `pxa-ssp.o`, `mmp-sspa.o`, and `spitz.o`.

## Control flow
Kbuild includes each `snd-soc-*` object when its matching `CONFIG_` symbol is enabled. Platform support objects are listed before machine support.

## Dependencies
The file depends on symbols declared in the adjacent Kconfig and on common kernel Kbuild rules.

## Integration points
It builds the CPU DAI/platform drivers that machine drivers such as Spitz reference by component name.

## Risks
Machine drivers can select CPU DAI symbols, but standalone object builds still depend on external PXA2xx library symbols and codec modules.

## Test/build signals
Expected artifacts include `snd-soc-pxa2xx`, `snd-soc-pxa2xx-ac97`, `snd-soc-pxa2xx-i2s`, `snd-soc-pxa-ssp`, `snd-soc-mmp-sspa`, and `snd-soc-spitz` when corresponding configs are enabled.
