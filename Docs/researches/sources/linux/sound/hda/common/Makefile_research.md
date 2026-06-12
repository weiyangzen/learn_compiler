# Research: sources/linux/sound/hda/common/Makefile

## Purpose

`Makefile` builds the common ALSA HD-audio codec object, `snd-hda-codec.o`, from shared binding, codec, jack, parser, controller, sysfs, proc, hwdep, and beep components.

## Important APIs and Data Structures

- `snd-hda-codec-y` is the aggregate object list for the common codec module.
- Always-built objects are `bind.o`, `codec.o`, `jack.o`, `auto_parser.o`, `sysfs.o`, and `controller.o`.
- Conditional objects are `proc.o`, `hwdep.o`, and `beep.o`, controlled by `CONFIG_SND_PROC_FS`, `CONFIG_SND_HDA_HWDEP`, and `CONFIG_SND_HDA_INPUT_BEEP`.
- `CFLAGS_controller.o := -I$(src)` adds the local include path for controller trace-point support.
- `obj-$(CONFIG_SND_HDA) := snd-hda-codec.o` connects the aggregate to the `SND_HDA` Kconfig symbol.

## Control Flow

Kbuild descends into this directory, accumulates the `snd-hda-codec-y` members, appends optional feature objects from Kconfig, applies the controller-specific CFLAGS, and links the aggregate when `CONFIG_SND_HDA` is enabled as built-in or module.

## Dependencies

The file depends on `CONFIG_SND_HDA`, `CONFIG_SND_PROC_FS`, `CONFIG_SND_HDA_HWDEP`, and `CONFIG_SND_HDA_INPUT_BEEP`. It also assumes the corresponding source files and shared HDA headers are available in the common directory and exported ALSA include paths.

## Integration Points

This is the build bridge from common HDA Kconfig choices to compiled codec infrastructure. Vendor codec drivers such as SigmaTel and VIA link against symbols from these objects, especially binding, auto-parser, jack, generic codec, and optional beep support.

## Risks

Omitting an always-needed object can create unresolved symbols in vendor drivers. Adding `beep.o` or `hwdep.o` without the matching Kconfig guards would pull optional subsystem dependencies into builds that did not select them. The trace-point include path is local to `controller.o`; moving trace headers without updating this flag can break compilation.

## Test and Build Signals

`make V=1` should show `snd-hda-codec.o` linked when `CONFIG_SND_HDA` is set. Enabling procfs, hwdep, or input beep should visibly add `proc.o`, `hwdep.o`, or `beep.o` to the aggregate. A successful allmodconfig or HDA-enabled build validates that common symbols are available to codec drivers.
