# Research: sources/linux/sound/pci/cs5535audio/Makefile

## Purpose

This Makefile defines the Kbuild object composition for the CS5535/CS5536 AC97 audio driver.

## Important APIs and Data Structures

- `snd-cs5535audio-y` always includes `cs5535audio.o` and `cs5535audio_pcm.o`.
- `snd-cs5535audio-$(CONFIG_PM_SLEEP)` adds `cs5535audio_pm.o`.
- `snd-cs5535audio-$(CONFIG_OLPC)` adds `cs5535audio_olpc.o`.
- `obj-$(CONFIG_SND_CS5535AUDIO)` links the composite object as `snd-cs5535audio.o`.

## Control Flow

Kbuild includes this file when descending into `sound/pci/cs5535audio`. It builds the core PCI/AC97 and PCM paths unconditionally for the module, then conditionally includes suspend/resume and OLPC XO-1 quirk support according to kernel configuration.

## Dependencies

The object list depends on `CONFIG_SND_CS5535AUDIO`, `CONFIG_PM_SLEEP`, and `CONFIG_OLPC`. It also depends on matching declarations in `cs5535audio.h`, where PM ops and OLPC helper prototypes collapse to stubs when the optional objects are not built.

## Integration Points

The Makefile is the bridge between Kconfig selection and the module's internal split across core probe, PCM DMA, PM, and OLPC quirk files. Its conditional objects must match the `#ifdef CONFIG_PM_SLEEP` and `#ifdef CONFIG_OLPC` call sites.

## Risks

If `cs5535audio_pm.o` or `cs5535audio_olpc.o` is selected inconsistently with the header stubs, builds can fail with missing symbols or duplicate definitions. The composite module name must stay aligned with the PCI driver's module metadata and `KBUILD_MODNAME` usage.

## Test and Build Signals

Build signals are object lists showing `cs5535audio.o` and `cs5535audio_pcm.o` for `CONFIG_SND_CS5535AUDIO`, `cs5535audio_pm.o` only for sleep-enabled PM builds, and `cs5535audio_olpc.o` only for OLPC-enabled builds.
