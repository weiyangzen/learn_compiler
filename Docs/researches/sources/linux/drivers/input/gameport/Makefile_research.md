# Research: sources/linux/drivers/input/gameport/Makefile

## Purpose

This Makefile maps gameport Kconfig symbols to the object files built for the generic gameport layer and individual host-controller drivers.

## Important APIs/Data Structures

- `obj-$(CONFIG_GAMEPORT) += gameport.o` builds the generic gameport bus and exported core helpers.
- `obj-$(CONFIG_GAMEPORT_EMU10K1) += emu10k1-gp.o` builds the SoundBlaster Live/Audigy PCI provider.
- `obj-$(CONFIG_GAMEPORT_FM801) += fm801-gp.o` builds the ForteMedia FM801 PCI provider.
- `obj-$(CONFIG_GAMEPORT_L4) += lightning.o` builds the PDPI Lightning 4 ISA provider.
- `obj-$(CONFIG_GAMEPORT_NS558) += ns558.o` builds the classic ISA/PnP provider.

## Control Flow

Kbuild evaluates each `obj-$()` assignment from the configured kernel options. Built-in selections link the object into the kernel image or parent object; module selections produce loadable modules. The generic core and host drivers are independent entries, but host drivers depend on APIs exported by `gameport.o`.

## Dependencies

The Makefile depends on symbols declared in `gameport/Kconfig`. Source-level dependencies include `linux/gameport.h` and the exported functions from `gameport.c`, but those are expressed by C includes and symbol resolution rather than Makefile rules.

## Integration Points

This file is the build integration point between configuration and implementation. Joystick drivers that select `GAMEPORT` rely on `gameport.o` being built, while physical adapter support is controlled by the remaining object mappings.

## Risks

If a new Kconfig option is added without a matching Makefile entry, it will be selectable but not build any driver. If an object is listed under the wrong symbol, kernel configs may unexpectedly include hardware probes or omit required providers. Module names are derived from object names and must stay aligned with Kconfig help text and user expectations.

## Test/Build Signals

Build signals include `make drivers/input/gameport/` compiling only objects selected by the relevant `CONFIG_GAMEPORT*` symbols, and module builds producing expected `.ko` names. A minimal `CONFIG_GAMEPORT=m` should build `gameport.ko`; enabling each host symbol should add the corresponding object.
