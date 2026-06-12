# Research: sources/linux/sound/parisc/Makefile

## Purpose

`sound/parisc/Makefile` maps the PA-RISC ALSA Kconfig symbols to kernel build objects. In this subset it builds the Harmony driver module object from `harmony.o`.

## Important APIs and Data Structures

- `snd-harmony-y := harmony.o` defines the object list for the composite `snd-harmony.o` target.
- `obj-$(CONFIG_SND_HARMONY) += snd-harmony.o` adds the target when the Kconfig symbol is built-in or modular.

## Control Flow

During kbuild evaluation, `CONFIG_SND_HARMONY=y` links `snd-harmony.o` into the built-in sound objects, while `CONFIG_SND_HARMONY=m` emits it as a loadable module. The composite target currently has exactly one implementation object, `harmony.o`.

## Dependencies

This file depends on kbuild variable conventions and the `CONFIG_SND_HARMONY` symbol defined in `sound/parisc/Kconfig`. It assumes `harmony.c` provides all needed driver code.

## Integration Points

The Makefile is the bridge between the Kconfig option and `harmony.c`. It also follows ALSA naming convention by producing a `snd-` prefixed driver object.

## Risks

The file is small, so risk is mainly omission: adding Harmony support in Kconfig without this object rule would make the option nonfunctional. Adding more source files later would require extending `snd-harmony-y`; otherwise code could compile only when included manually elsewhere.

## Test/Build Signals

Build signals include `make M=sound/parisc CONFIG_SND_HARMONY=m` attempting to compile `harmony.o` and link `snd-harmony.ko`, or a built-in PA-RISC sound build including `snd-harmony.o`. There are no runtime signals in the Makefile itself.
