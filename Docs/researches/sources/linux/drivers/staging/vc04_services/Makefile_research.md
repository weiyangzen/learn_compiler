# Research: sources/linux/drivers/staging/vc04_services/Makefile

## Purpose
This Makefile connects the VC04 staging-service directory to the BCM2835 audio subdirectory. It adds `bcm2835-audio/` to the build when `CONFIG_SND_BCM2835` is enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_SND_BCM2835) += bcm2835-audio/`.

## Control Flow
Kbuild evaluates the conditional object assignment. If `CONFIG_SND_BCM2835=y` or `m`, it descends into the `bcm2835-audio` subdirectory with the matching built-in or module mode.

## Dependencies
The Makefile depends on the Kconfig symbol `SND_BCM2835`, defined by `bcm2835-audio/Kconfig` and exposed through the parent Kconfig file.

## Integration Points
It is the build integration point for all listed BCM2835 audio sources. The subdirectory Makefile then composes `snd-bcm2835.o` from `bcm2835.o`, `bcm2835-ctl.o`, `bcm2835-pcm.o`, and `bcm2835-vchiq.o`.

## Risks
Because the parent rule is controlled only by `CONFIG_SND_BCM2835`, any mismatch between Kconfig dependencies and source dependencies will surface at compile time. There are no local phony targets or special flags here.

## Test/Build Signals
Build validation is visible in Kbuild logs descending into `drivers/staging/vc04_services/bcm2835-audio/` and producing either a built-in object or `snd-bcm2835.ko` depending on the configuration.
