# Research: sources/linux/sound/arm/Makefile

## Purpose
`sound/arm/Makefile` maps ARM ALSA Kconfig symbols to Kbuild objects for the AACI driver and PXA2xx helper library.

## Important APIs/Data Structures
- `obj-$(CONFIG_SND_ARMAACI) += snd-aaci.o` builds the AACI module/built-in object.
- `snd-aaci-y := aaci.o` defines the AACI composite contents.
- `obj-$(CONFIG_SND_PXA2XX_LIB) += snd-pxa2xx-lib.o` builds the PXA helper library.
- `snd-pxa2xx-lib-y := pxa2xx-pcm-lib.o` always includes PCM DMAengine helper code when the library is selected.
- `snd-pxa2xx-lib-$(CONFIG_SND_PXA2XX_LIB_AC97) += pxa2xx-ac97-lib.o` conditionally adds AC97 hardware support.

## Control Flow
Kbuild evaluates the config symbols and constructs composite objects. AACI is a single-source composite. The PXA library always contains PCM support and conditionally contains AC97 support.

## Dependencies
- Symbols defined in `sound/arm/Kconfig` and selected by platform/audio drivers.
- Source files `aaci.c`, `pxa2xx-pcm-lib.c`, and `pxa2xx-ac97-lib.c`.
- Core ALSA and DMAengine objects selected by Kconfig.

## Integration Points
- Produces `snd-aaci` for ARM PrimeCell PL041 hardware.
- Produces `snd-pxa2xx-lib` as an exported-symbol helper module/library for PXA platform or ASoC users.
- The AC97 object is linked into the same PXA helper object, so its exported symbols share the helper module lifetime.

## Risks
- If `SND_PXA2XX_LIB_AC97` is selected without the callers expecting AC97 symbols, extra hardware support is linked into the helper.
- Composite module symbol exports require callers to depend on/select the correct library symbol.
- No per-object flags are present; architecture-specific assembly in `aaci.c` relies on ARM-only Kconfig gating.

## Test/Build Signals
- `CONFIG_SND_ARMAACI=m` should produce `snd-aaci.ko`.
- `CONFIG_SND_PXA2XX_LIB=m` should produce `snd-pxa2xx-lib.ko`.
- Builds with and without `CONFIG_SND_PXA2XX_LIB_AC97` should differ by inclusion of AC97 exported symbols.
