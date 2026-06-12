# Research: sources/linux/sound/soc/mediatek/mt8186/Makefile

## Purpose
Defines how the MT8186 MediaTek ASoC support is built. It assembles the platform AFE object from the MT8186 PCM core, clock, GPIO, DAI, control, and common-code objects, then wires that object and the MT6366 machine driver to Kconfig symbols.

## Important APIs/Data Structures
- `snd-soc-mt8186-afe-y` lists the object files linked into `snd-soc-mt8186-afe.o`.
- `obj-$(CONFIG_SND_SOC_MT8186)` enables the MT8186 AFE platform driver.
- `obj-$(CONFIG_SND_SOC_MT8186_MT6366)` enables the MT8186 plus MT6366 machine driver object.
- Included platform pieces are `mt8186-afe-pcm.o`, `mt8186-audsys-clk.o`, `mt8186-afe-clk.o`, `mt8186-afe-gpio.o`, ADDA/I2S/TDM/PCM/SRC/HW gain/hostless DAI objects, misc control, and MT6366 common code.

## Control Flow
The build system first aggregates every file in `snd-soc-mt8186-afe-y` into one composite module or built-in object. Kernel configuration then decides whether the composite AFE platform driver and the separate MT6366 machine driver are linked into the build.

## Dependencies
- Depends on Kbuild composite-object semantics.
- Depends on `CONFIG_SND_SOC_MT8186` for the AFE driver and `CONFIG_SND_SOC_MT8186_MT6366` for the board/machine driver.
- The object list assumes each named C file exports or registers the symbols used by the combined AFE driver.

## Integration Points
- Integrates all MT8186 AFE submodules into one driver unit, so registration callbacks in `mt8186-afe-pcm.c` can refer to functions implemented in the sibling object files.
- Connects the platform driver to the kernel's SoC audio build graph.
- The MT6366 machine driver is built separately but shares common MT8186/MT6366 code listed in the platform aggregate.

## Risks
- Removing an object from `snd-soc-mt8186-afe-y` can create unresolved references or silently omit a DAI from the combined driver.
- Adding a new DAI implementation without adding its object here means the source may compile in isolation but never reach the final driver.
- Kconfig mismatches between the platform and machine entries can produce boards with the codec path built but the AFE platform missing, or vice versa.

## Test/Build Signals
- Build signal is successful `CONFIG_SND_SOC_MT8186` compilation and link of `snd-soc-mt8186-afe.o`.
- Runtime signal is platform-driver probe for `mt8186-audio` with all sub-DAIs present in the combined component.
- A practical integration signal is that enabling `CONFIG_SND_SOC_MT8186_MT6366` also links `mt8186-mt6366.o` without unresolved MT8186 common symbols.
