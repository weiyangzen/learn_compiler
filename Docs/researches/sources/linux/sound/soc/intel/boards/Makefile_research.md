# Research: sources/linux/sound/soc/intel/boards/Makefile

## Purpose
This Makefile maps Intel ASoC machine-driver Kconfig symbols to kernel objects. It also defines multi-object module composition for SOF SoundWire and common helper modules.

## Important APIs/Data Structures
- `snd-soc-*-y := ...` assigns source object membership for each module.
- `obj-$(CONFIG_...) += ...` binds Kconfig symbols to compiled modules.
- The work-item objects include `bdw-rt5650.o`, `bdw-rt5677.o`, `bdw_rt286.o`, `bytcht_cx2072x.o`, `bytcht_da7213.o`, `bytcht_es8316.o`, `bytcht_nocodec.o`, `bytcr_rt5640.o`, `bytcr_rt5651.o`, `bytcr_wm5102.o`, `cht_bsw_max98090_ti.o`, `cht_bsw_nau8824.o`, and `cht_bsw_rt5645.o`.

## Control Flow
Kbuild includes this file during the kernel build. For each enabled config symbol, Kbuild creates the named module from its `*-y` object list. Common helpers are compiled independently when their hidden Kconfig symbols are selected.

## Dependencies
The Makefile depends on Kconfig to prevent invalid build combinations. It does not perform dependency checks itself; it assumes the symbols have already selected the required codec and platform support.

## Integration Points
The Makefile is the build bridge between `Kconfig` and the C files. For example, `CONFIG_SND_SOC_INTEL_BYTCR_RT5640_MACH` builds `snd-soc-sst-bytcr-rt5640.o`, which contains `bytcr_rt5640.o`, and `CONFIG_SND_SOC_INTEL_CHT_BSW_RT5645_MACH` builds `snd-soc-sst-cht-bsw-rt5645.o`.

## Risks
Symbol/object naming mismatches would silently omit a machine driver even when Kconfig enables it. The Makefile also includes many drivers outside this work item, so edits must avoid changing unrelated module mappings.

## Test/Build Signals
Kbuild should be able to resolve every `obj-$(CONFIG_...)` target to a corresponding `*-y` assignment. For this subset, the listed source files all have Makefile object entries and Kconfig symbols.
