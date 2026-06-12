# Research: sources/linux/sound/soc/sof/xtensa/Kconfig

## Purpose
This Kconfig fragment defines the SOF Xtensa DSP support symbol.

## Important APIs/Data Structures
The sole symbol is `SND_SOC_SOF_XTENSA`, declared as tristate. It controls whether Xtensa architecture support is built.

## Control Flow
There is no runtime control flow. Kconfig selection controls whether the Xtensa Makefile object is included in the build.

## Dependencies
No explicit dependencies are listed in this fragment; parent SOF platform Kconfig entries are expected to select it when they need Xtensa oops/stack support.

## Integration Points
The symbol feeds `xtensa/Makefile`, which builds `snd-sof-xtensa-dsp.o` from `core.o`.

## Risks
Because the symbol has no prompt or dependency here, it relies on correct selection by other SOF platform symbols. Missing selection would leave Xtensa DSP crash decoding unavailable.

## Test/Build Signals
Build signal is `CONFIG_SND_SOC_SOF_XTENSA=y/m` producing the Xtensa support object. Runtime signal is decoded Xtensa firmware oops output through SOF debug paths.
