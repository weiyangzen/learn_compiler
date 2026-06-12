# Research: sources/linux/sound/firewire/Makefile

## Purpose

`sound/firewire/Makefile` maps FireWire ALSA Kconfig symbols to the common FireWire audio library, the iSight module, and family-specific driver subdirectories.

## Important APIs and Data Structures

- `CFLAGS_amdtp-stream.o := -I$(src)` ensures trace header inclusion works for `define_trace.h`.
- `snd-firewire-lib-y` aggregates `lib.o`, `iso-resources.o`, `packets-buffer.o`, `fcp.o`, `cmp.o`, `amdtp-stream.o`, and `amdtp-am824.o`.
- `snd-isight-y := isight.o` defines the iSight module object.
- `obj-$(CONFIG_*)` entries select the common library, iSight object, and driver subdirectories.

## Control Flow

Kbuild reads this Makefile when building `sound/firewire`. If `CONFIG_SND_FIREWIRE_LIB` is enabled, it links the shared library object from the listed components. Concrete driver symbols add subdirectories or module objects for DICE, OXFW, iSight, Fireworks, BeBoB, Digi00x, TASCAM, MOTU, and Fireface.

## Dependencies

Object selection depends on Kconfig symbols from `sound/firewire/Kconfig`. The trace include flag depends on `amdtp-stream.c` creating tracepoints from `amdtp-stream-trace.h`.

## Integration Points

This Makefile is the build bridge between FireWire audio configuration and source files. The common library object provides exported AMDTP, AM824, FCP, CMP, ISO resource, packet-buffer, and shared helper APIs used by the family-specific subdrivers.

## Risks

Removing `-I$(src)` can break tracepoint generation for `amdtp-stream.o`. Omitting a library component can create missing symbols in multiple FireWire drivers. Incorrect subdirectory conditions can build drivers without their Kconfig dependencies or exclude selected drivers.

## Test and Build Signals

Build signals include `snd-firewire-lib.o` containing all listed common objects, `amdtp-stream.o` compiling tracepoints successfully, `snd-isight.o` building for `CONFIG_SND_ISIGHT`, and each enabled family symbol descending into the expected subdirectory.
