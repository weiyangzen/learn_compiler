# Research: sources/linux/sound/x86/Kconfig

## Purpose
This Kconfig file introduces the x86-specific sound driver menu and the HDMI LPE audio option for Intel Atom platforms without HD-audio.

## Important APIs/Data Structures
The relevant symbols are `SND_X86` and `HDMI_LPE_AUDIO`. `SND_X86` is a boolean menu gated by `X86` and defaults to enabled. `HDMI_LPE_AUDIO` is tristate, depends on `DRM_I915`, and selects `SND_PCM`.

## Control Flow
Kconfig evaluation first exposes `SND_X86` on x86 builds. If selected, it exposes `HDMI_LPE_AUDIO`; enabling that symbol causes the Makefile to build the HDMI LPE ALSA driver object.

## Dependencies
The driver is tied to Intel i915 display support through `DRM_I915` and to ALSA PCM core through `SND_PCM`.

## Integration Points
`sources/linux/sound/x86/Makefile` maps `CONFIG_HDMI_LPE_AUDIO` to `snd-hdmi-lpe-audio.o`, whose source is `intel_hdmi_audio.c`.

## Risks
The option assumes platform-device data supplied by i915; enabling it without matching platform support will build the module but not create a functioning sound card.

## Test/Build Signals
Configuration tests are `CONFIG_SND_X86=y` and `CONFIG_HDMI_LPE_AUDIO=m/y`. Build signals are inclusion of `sound/x86/snd-hdmi-lpe-audio.o` and successful linkage with ALSA and i915 headers.
