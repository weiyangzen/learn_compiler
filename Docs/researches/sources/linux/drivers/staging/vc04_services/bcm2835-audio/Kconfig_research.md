# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/Kconfig

## Purpose
This Kconfig file defines the `SND_BCM2835` option for the Raspberry Pi BCM2835 built-in audio driver. It describes support for 3.5mm and HDMI audio through the VCHIQ firmware messaging interface.

## Important APIs/Data Structures
The main symbol is `config SND_BCM2835`, a tristate named `BCM2835 Audio`. It depends on `(ARCH_BCM2835 || COMPILE_TEST) && SND`, selects `SND_PCM`, and selects `BCM2835_VCHIQ` when `HAS_DMA` is true.

## Control Flow
Kconfig exposes the option when the parent `vc04_services/Kconfig` condition allows it and the dependency expression is satisfied. Selecting it causes the parent and subdirectory Makefiles to include the BCM2835 audio module objects.

## Dependencies
The option depends on ALSA core support through `SND`, platform or compile-test eligibility, and VCHIQ when DMA support is present. The source files rely on ALSA PCM/control APIs and Raspberry Pi VCHIQ interfaces.

## Integration Points
This symbol drives `vc04_services/Makefile` and `bcm2835-audio/Makefile`. It also determines whether the VCHIQ audio driver and ALSA controls/PCM paths are compiled.

## Risks
The conditional `select BCM2835_VCHIQ if HAS_DMA` means compile-test environments without matching VCHIQ definitions may still expose dependency issues. Since this is a staging driver, interface churn in VCHIQ or ALSA can break the build even when Kconfig dependencies are satisfied.

## Test/Build Signals
Configuration tests should check `SND_BCM2835=m` and `SND_BCM2835=y` with `ARCH_BCM2835` and `COMPILE_TEST`. Build signals include successful compilation of `snd-bcm2835.o` and resolution of ALSA/VCHIQ symbols.
