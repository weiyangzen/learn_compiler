# Research: sources/linux/sound/pci/rme9652/Makefile

## Purpose

This Makefile declares the ALSA PCI build targets for the RME9652-related driver directory. It maps three kernel configuration symbols to three loadable or built-in ALSA modules: classic RME9652, HDSP, and HDSPM.

## Important APIs and Data Structures

- `snd-rme9652-y := rme9652.o` defines the object list for the `snd-rme9652` module.
- `snd-hdsp-y := hdsp.o` defines the object list for the `snd-hdsp` module.
- `snd-hdspm-y := hdspm.o` defines the object list for the `snd-hdspm` module.
- `obj-$(CONFIG_SND_RME9652) += snd-rme9652.o` includes the RME9652 module when the corresponding Kconfig symbol is enabled.
- `obj-$(CONFIG_SND_HDSP) += snd-hdsp.o` includes the HDSP module when enabled.
- `obj-$(CONFIG_SND_HDSPM) +=snd-hdspm.o` includes the HDSPM module when enabled. The missing space after `+=` is stylistically unusual but still parsed by kbuild as an append assignment.

## Control Flow

There is no runtime control flow in this file. During kbuild evaluation, each `snd-*-y` variable defines the constituent object files for a composite module. The `obj-*` lines then decide whether each composite module is built based on the final value of its `CONFIG_*` symbol.

When a config symbol is `m`, kbuild builds the corresponding `snd-*.ko` module. When it is `y`, kbuild links the object into the built-in kernel object for this directory. When unset, the target is omitted.

## Dependencies

- Depends on the parent ALSA PCI kbuild hierarchy including this directory's Makefile.
- Depends on Kconfig symbols `CONFIG_SND_RME9652`, `CONFIG_SND_HDSP`, and `CONFIG_SND_HDSPM`.
- Depends on sibling source files `rme9652.c`, `hdsp.c`, and `hdspm.c` being present and compiling to the listed object files.
- Uses standard kernel kbuild composite-object naming conventions.

## Integration Points

- Integrates with the top-level kernel build through `obj-*` assignments.
- Provides module target names that users and packaging tools see as `snd-rme9652`, `snd-hdsp`, and `snd-hdspm`.
- Keeps the three related RME PCI audio drivers independently selectable rather than linking them into a shared module.

## Risks

- The `obj-$(CONFIG_SND_HDSPM) +=snd-hdspm.o` line lacks the whitespace used by the preceding two `obj-*` lines. This is not expected to break kbuild, but it is easy to miss in style or mechanical parsing tools.
- Any future split of a driver into multiple objects must update the matching `snd-*-y` variable; otherwise the module link will omit required code.
- Build behavior is entirely controlled by external Kconfig definitions, so this file alone does not show dependency constraints such as PCI or ALSA core requirements.

## Test and Build Signals

- Enabling `CONFIG_SND_RME9652=m` should produce `snd-rme9652.ko` from `rme9652.o`.
- Enabling `CONFIG_SND_HDSP=m` should produce `snd-hdsp.ko` from `hdsp.o`.
- Enabling `CONFIG_SND_HDSPM=m` should produce `snd-hdspm.ko` from `hdspm.o`.
- Enabling any of the symbols as built-in should include the matching object in the built-in ALSA PCI sound objects.
- A focused build check is to run kbuild for this directory or a kernel configuration containing these symbols and confirm no missing-object or unresolved-symbol errors originate from the Makefile mappings.
