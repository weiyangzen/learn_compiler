# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/Makefile

## Purpose
This Makefile builds the BCM2835 ALSA audio driver module or built-in object. It maps `CONFIG_SND_BCM2835` to `snd-bcm2835.o` and lists the component source objects.

## Important APIs/Data Structures
The key assignments are `obj-$(CONFIG_SND_BCM2835) += snd-bcm2835.o` and `snd-bcm2835-objs := bcm2835.o bcm2835-ctl.o bcm2835-pcm.o bcm2835-vchiq.o`.

## Control Flow
Kbuild links the four component objects into one logical driver object whenever `SND_BCM2835` is enabled. Module builds produce the combined `snd-bcm2835.ko`; built-in builds link it into the kernel image.

## Dependencies
The Makefile depends on the `SND_BCM2835` Kconfig symbol. The listed objects depend on ALSA core/PCM/control support and Raspberry Pi VCHIQ headers and symbols.

## Integration Points
`bcm2835.o` provides VCHIQ-driver registration and card creation, `bcm2835-ctl.o` provides ALSA mixer and SPDIF controls, `bcm2835-pcm.o` provides PCM playback operations, and `bcm2835-vchiq.o` provides firmware transport.

## Risks
All four object files are always linked when the driver is enabled, so missing dependencies in any one component fail the entire driver build. There are no conditional per-feature object splits for HDMI, headphones, or SPDIF.

## Test/Build Signals
Build validation is a successful link of `snd-bcm2835.o` with no unresolved ALSA or VCHIQ symbols. Runtime validation is handled by the component files after the module registers with the VCHIQ bus.
