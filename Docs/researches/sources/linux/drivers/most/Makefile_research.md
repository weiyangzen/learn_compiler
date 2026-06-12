# Research: sources/linux/drivers/most/Makefile

## Purpose

`Makefile` maps MOST Kconfig symbols to build objects. It builds the core stack from `core.o` and `configfs.o`, and conditionally builds USB, character-device, and sound component modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_MOST) += most_core.o` builds the core object/module.
- `most_core-y := core.o configfs.o` links core bus logic and configfs support into `most_core`.
- `obj-$(CONFIG_MOST_USB_HDM) += most_usb.o`, `obj-$(CONFIG_MOST_CDEV) += most_cdev.o`, and `obj-$(CONFIG_MOST_SND) += most_snd.o` build optional modules.

## Control Flow

- Kbuild expands `obj-$(CONFIG_...)` based on each symbol's value. `y` links into the built-in object, `m` builds a module, and unset omits it.
- `most_core-y` defines composite-object membership for the MOST core target.

## Dependencies

- Depends on symbols declared in the adjacent `Kconfig`.
- Requires the referenced source files to exist in this directory when their symbols are enabled.
- `core.o` and `configfs.o` are inseparable for `most_core` in this build layout.

## Integration Points

- Integrates with the kernel Kbuild system under `drivers/most`.
- Produces module/object names documented by Kconfig help text: `most_core`, `most_usb`, `most_cdev`, and `most_snd`.
- Ensures configfs support is part of the core rather than a standalone optional module.

## Risks

- If a selected optional component source is absent or has unmet dependencies, the build fails at compile/link time.
- Because `configfs.o` is always part of `most_core`, the top-level Kconfig dependency on configfs is mandatory for every MOST build.
- Changing object names here must stay synchronized with module init/exit names, Kconfig help text, and userspace expectations.

## Test/Build Signals

- Build matrix should verify each object is produced for `CONFIG_MOST=m/y` and optional component symbols set to `m/y`.
- `make drivers/most/` or equivalent subtree builds should confirm `most_core` links both `core.o` and `configfs.o`.
- Module packaging tests should confirm expected module filenames for modular builds.
