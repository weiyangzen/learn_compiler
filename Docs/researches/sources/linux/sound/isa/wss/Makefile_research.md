# Research: sources/linux/sound/isa/wss/Makefile

## Purpose
This Makefile wires the ALSA WSS support library into the kernel build. It defines the object composition for `snd-wss-lib` and makes that module/object conditional on `CONFIG_SND_WSS_LIB`.

## Important APIs and Data Structures
The important build variables are `snd-wss-lib-y := wss_lib.o` and `obj-$(CONFIG_SND_WSS_LIB) += snd-wss-lib.o`. There are no C APIs or runtime data structures in this file.

## Control Flow
Kbuild evaluates `CONFIG_SND_WSS_LIB`. When enabled, it builds `wss_lib.o` into the `snd-wss-lib.o` module or built-in object, depending on the configuration. If the option is disabled, the WSS library is omitted.

## Dependencies
The file depends on the kernel Kbuild object naming conventions and on `wss_lib.c` being present in the same directory. It is indirectly selected by drivers that require the WSS common library.

## Integration Points
The output object provides exported symbols from `wss_lib.c` to WSS-compatible ISA sound drivers. Higher-level Kconfig entries use `CONFIG_SND_WSS_LIB` to pull in this Makefile target.

## Risks
The file is small, but incorrect object names would break all consumers of the exported WSS helpers. Because the object is a library module, configuration mismatches can surface as missing symbols in dependent drivers.

## Test and Build Signals
Build confirmation is seeing `wss_lib.o` compiled and `snd-wss-lib.o` linked when `CONFIG_SND_WSS_LIB=y` or `m`. Negative signals include Kbuild errors for missing `wss_lib.o` or unresolved `snd_wss_*` symbols in dependent modules.
