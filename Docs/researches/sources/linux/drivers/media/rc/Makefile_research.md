# Research: sources/linux/drivers/media/rc/Makefile

## Purpose
This Makefile builds the Linux media remote-control subsystem core, raw decoders, keymaps, and standalone receiver/transmitter drivers.

## Important APIs/Data Structures
The key Kbuild aggregate is `rc-core-y := rc-main.o rc-ir-raw.o`, with optional additions for `lirc_dev.o`, CEC keymaps, and `bpf-lirc.o`. Individual `obj-$(CONFIG_...)` lines map Kconfig symbols to driver objects or subdirectories.

## Control Flow
Kbuild conditionally includes objects based on config state. Decoder objects are grouped separately from device objects, and comments require alphabetical sorting by Kconfig name. `obj-y += keymaps/` always descends into keymaps.

## Dependencies
The file depends on Kbuild and the symbols declared in `drivers/media/rc/Kconfig` and subordinate Kconfig files.

## Integration Points
It connects `CONFIG_BPF_LIRC_MODE2` to `bpf-lirc.o`, `CONFIG_RC_ATI_REMOTE` to `ati_remote.o`, GPIO/USB/PNP driver symbols to their sources, and `CONFIG_IR_IMG` to the `img-ir/` subdirectory.

## Risks
Ordering drift can conflict with maintainership expectations. A missing object mapping would make a visible Kconfig option nonfunctional; a stale object mapping would break builds.

## Test/Build Signals
Expected signals are successful builds for selected rc-core, decoder, and device symbols. The Makefile should emit modules named consistently with Kconfig help text.
