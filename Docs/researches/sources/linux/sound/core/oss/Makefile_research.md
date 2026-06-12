# Research: sources/linux/sound/core/oss/Makefile

## Purpose
This Makefile controls which ALSA OSS emulation objects are built for mixer and PCM compatibility modules.

## Important APIs/Data Structures
The key build variables are `snd-mixer-oss-y`, `snd-pcm-oss-y`, `snd-pcm-oss-$(CONFIG_SND_PCM_OSS_PLUGINS)`, and `obj-$(CONFIG_SND_MIXER_OSS)`/`obj-$(CONFIG_SND_PCM_OSS)`.

## Control Flow
When `CONFIG_SND_MIXER_OSS` is enabled, the build links `mixer_oss.o` into `snd-mixer-oss.o`. When `CONFIG_SND_PCM_OSS` is enabled, it links `pcm_oss.o` into `snd-pcm-oss.o`. If `CONFIG_SND_PCM_OSS_PLUGINS` is also enabled, plugin helpers such as `pcm_plugin.o`, `io.o`, `copy.o`, `linear.o`, `mulaw.o`, `route.o`, and `rate.o` are added to the PCM OSS module.

## Dependencies
It depends on Kbuild conventions and the ALSA OSS configuration symbols. The listed object files depend on local `pcm_plugin.h` and ALSA core/PCM headers.

## Integration Points
This file is the build integration point for all `sound/core/oss` compatibility sources. It decides whether the plugin files researched in this group participate in a kernel build.

## Risks
Changing object membership can silently remove runtime conversion support from OSS PCM emulation. The plugin list must stay aligned with `pcm_oss.c` expectations and `CONFIG_SND_PCM_OSS_PLUGINS`.

## Test/Build Signals
Build validation is enabling `CONFIG_SND_MIXER_OSS`, `CONFIG_SND_PCM_OSS`, and `CONFIG_SND_PCM_OSS_PLUGINS` and confirming the expected module/object composition. Runtime signals are presence of OSS mixer/PCM devices and successful plugin-based format conversion.
