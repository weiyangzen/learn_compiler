# Research: sources/linux/sound/hda/codecs/Makefile

## Purpose
This Makefile maps HD-Audio codec Kconfig symbols to codec driver objects and subdirectories.

## Important APIs/Data Structures
It sets `subdir-ccflags-y` to include `../common`, defines per-module object lists such as `snd-hda-codec-generic-y := generic.o`, and conditionally adds codec modules with `obj-$(CONFIG_...)`. It also unconditionally descends into `cirrus/`, `hdmi/`, `realtek/`, and `side-codecs/`.

## Control Flow
Kbuild applies the common include path, enters codec family subdirectories, and builds each codec object when its corresponding config symbol is enabled. Module names differ from source file names where needed, such as `snd-hda-codec-idt.o` built from `sigmatel.o`.

## Dependencies
It depends on Kbuild, the codec Kconfig symbols, codec source files in this directory, and common HDA headers under `../common`.

## Integration Points
This file consumes symbols from `sound/hda/codecs/Kconfig` and contributes objects to the top-level HDA build from `sound/hda/Makefile`. It ensures individual codec drivers are packaged under expected module names.

## Risks
Symbol/object mismatches would omit codec support or break builds. The unconditional subdirectory traversal relies on child Makefiles to honor their own config symbols. Include path changes can break codec sources that rely on common headers.

## Test/Build Signals
Validation is building each codec option as built-in and module, checking generated module names, and ensuring subdirectory codecs still build through their own Makefiles.
