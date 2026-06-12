# Research: sources/linux/sound/arm/Kconfig

## Purpose
`sound/arm/Kconfig` declares ALSA options for ARM-specific legacy sound drivers and helper libraries, separate from ASoC drivers.

## Important APIs/Data Structures
- `menuconfig SND_ARM` gates the ARM sound devices menu and depends on `ARM`.
- `SND_ARMAACI` selects the ARM PrimeCell PL041 AC Link driver, depends on `ARM_AMBA`, and selects `SND_PCM` and `SND_AC97_CODEC`.
- `SND_PXA2XX_LIB` is a tristate helper library symbol selecting `SND_DMAENGINE_PCM`.
- `SND_PXA2XX_LIB_AC97` is a boolean helper that controls inclusion of PXA AC97 support in the library object.

## Control Flow
Kconfig evaluation exposes `SND_ARM` only on ARM builds. If enabled, the AACI driver can be built as built-in or module when AMBA support exists. PXA helper symbols are selected by other platform/audio drivers rather than shown as end-user choices here.

## Dependencies
- Core ALSA symbols such as `SND_PCM`, `SND_AC97_CODEC`, and `SND_DMAENGINE_PCM`.
- ARM and AMBA platform support.
- Kbuild rules in `sound/arm/Makefile` consume the symbols defined here.

## Integration Points
- `SND_ARMAACI` controls building `snd-aaci.o` from `aaci.c`.
- `SND_PXA2XX_LIB` controls building `snd-pxa2xx-lib.o` from `pxa2xx-pcm-lib.c`.
- `SND_PXA2XX_LIB_AC97` adds `pxa2xx-ac97-lib.c` to the PXA helper library.

## Risks
- PXA AC97 support is a boolean add-on to a tristate library; invalid selector combinations must be avoided by selecting drivers.
- This menu explicitly points ASoC drivers elsewhere, so new SoC audio drivers should not be added here casually.
- AACI depends on AMBA; enabling `SND_ARM` alone does not make it buildable.

## Test/Build Signals
- ARM `allyesconfig`/`allmodconfig` should include AACI when AMBA is enabled.
- PXA users should verify `snd-pxa2xx-lib.o` includes AC97 objects only when `SND_PXA2XX_LIB_AC97=y`.
- Non-ARM builds should not expose the `SND_ARM` menu.
