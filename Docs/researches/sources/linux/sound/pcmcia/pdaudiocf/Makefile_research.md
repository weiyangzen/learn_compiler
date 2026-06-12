# Research: sources/linux/sound/pcmcia/pdaudiocf/Makefile

## Purpose

This Makefile defines the Sound Core PDAudioCF ALSA PCMCIA driver object composition. It links the PCMCIA shell with the core hardware, IRQ, and PCM implementation files.

## Important APIs and Data Structures

- `snd-pdaudiocf-y := pdaudiocf.o pdaudiocf_core.o pdaudiocf_irq.o pdaudiocf_pcm.o` declares the object files linked into the driver.
- `obj-$(CONFIG_SND_PDAUDIOCF) += snd-pdaudiocf.o` builds the module or built-in object when PDAudioCF support is selected.

## Control Flow

Kbuild compiles and links the four listed objects into `snd-pdaudiocf.o` whenever `CONFIG_SND_PDAUDIOCF` is enabled. The PCMCIA-facing source provides probe/remove, while the other objects satisfy the creation, AK4117, power, IRQ, and PCM functions declared in `pdaudiocf.h`.

## Dependencies

The file depends on `CONFIG_SND_PDAUDIOCF` from `sound/pcmcia/Kconfig` and the parent PCMCIA ALSA build. The named sources depend on ALSA PCM, PCMCIA services, AK4117 support, I/O port access, and interrupt handling.

## Integration Points

It links the module containing `module_pcmcia_driver()` from `pdaudiocf.c` with the implementation files that provide `snd_pdacf_create()`, `snd_pdacf_ak4117_create()`, `snd_pdacf_pcm_new()`, and interrupt handlers.

## Risks

Dropping any object from `snd-pdaudiocf-y` would leave missing lifecycle, PCM, or IRQ symbols. A mismatch with the Kconfig symbol would prevent the driver from building for selected hardware.

## Test and Build Signals

The expected build signal is that `CONFIG_SND_PDAUDIOCF=m/y` produces `snd-pdaudiocf.o` from all four objects with no unresolved symbols from `pdaudiocf.h`.
