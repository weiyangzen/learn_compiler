# Research: sources/linux/sound/soc/mediatek/mt8365/Makefile

## Purpose

This Makefile wires the MT8365 ASoC platform and machine drivers into the Linux kernel build. It defines which MT8365 object files form the platform PCM driver and which Kconfig symbols select the platform or board-specific machine driver.

## Important APIs/Data Structures

- `snd-soc-mt8365-pcm-y` is the composite object list for the MT8365 platform driver.
- `obj-$(CONFIG_SND_SOC_MT8365)` builds `snd-soc-mt8365-pcm.o` when the MT8365 platform driver is enabled.
- `obj-$(CONFIG_SND_SOC_MT8365_MT6357)` builds `mt8365-mt6357.o` for the MT8365 plus MT6357 machine driver.
- The platform object list includes clock, PCM core, ADDA, DMIC, I2S, and PCM-DAI objects.

## Control Flow

Kbuild expands `snd-soc-mt8365-pcm-y` into a linked composite module/object. When `CONFIG_SND_SOC_MT8365` is set, the platform driver is built from `mt8365-afe-clk.o`, `mt8365-afe-pcm.o`, `mt8365-dai-adda.o`, `mt8365-dai-dmic.o`, `mt8365-dai-i2s.o`, and `mt8365-dai-pcm.o`. The machine driver is controlled independently by its own Kconfig symbol.

## Dependencies

The file depends on Linux Kbuild conventions and on Kconfig symbols declared elsewhere. The listed object files must provide mutually consistent symbols, especially registration callbacks and helpers shared through MT8365 headers.

## Integration Points

- `mt8365-afe-pcm.o` is the central platform object and links against DAI registration functions from the other objects.
- `mt8365-afe-clk.o` provides clock and top clock-gate helpers used by PCM and DAI objects.
- `mt8365-dai-adda.o` and `mt8365-dai-dmic.o` register backend DAIs that are combined into the platform component.
- The machine driver `mt8365-mt6357.o` is built separately and binds the platform DAIs to board codec routing.

## Risks

- Removing an object from `snd-soc-mt8365-pcm-y` can leave unresolved symbols or silently drop a DAI from the combined platform.
- Adding a new MT8365 DAI implementation requires both this object list and platform registration flow to be updated; changing only one side is insufficient.
- Platform and machine Kconfig symbols are independent, so machine-driver builds can fail if they assume unavailable platform symbols.

## Test/Build Signals

- Primary signal is a kernel build with `CONFIG_SND_SOC_MT8365=y` or `m`, which should link `snd-soc-mt8365-pcm`.
- A second build with `CONFIG_SND_SOC_MT8365_MT6357` enabled validates the machine-driver line.
- Link-time unresolved symbol errors are the most likely failure mode for this file.
