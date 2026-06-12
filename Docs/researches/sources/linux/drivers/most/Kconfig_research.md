# Research: sources/linux/drivers/most/Kconfig

## Purpose

`Kconfig` defines the build-time configuration menu for the MOST (Media Oriented Systems Transport) driver stack. It gates the core and selectable hardware/component modules used to expose MOST channels through USB, character devices, and sound.

## Important APIs/Data Structures

- `menuconfig MOST` is the top-level tristate for MOST support.
- `MOST` depends on `HAS_DMA` and `CONFIGFS_FS`, defaults to `n`, and builds the core module as `most_core` when modular.
- `MOST_USB_HDM` selects USB hardware-interface support and depends on `USB`.
- `MOST_CDEV` enables the character-device component.
- `MOST_SND` enables the sound component, depends on `SND`, and selects `SND_PCM`.

## Control Flow

- Kconfig has declarative control flow: the `if MOST` block exposes component options only when the core MOST support is enabled.
- Dependency expressions decide whether options are visible/selectable and whether related Makefile objects can be built.

## Dependencies

- The core stack requires DMA-capable architecture support and configfs support.
- USB support is required for the USB HDM module.
- ALSA sound support is required for the sound component, and PCM support is selected automatically.

## Integration Points

- Symbols here are consumed by `sources/linux/drivers/most/Makefile` to build `most_core.o`, `most_usb.o`, `most_cdev.o`, and `most_snd.o`.
- The help text documents the user-facing module names and expected pairing of at least one component and one hardware interface.

## Risks

- The top-level dependency uses `CONFIGFS_FS`; if Kconfig conventions expect bare symbol names in this tree, this dependency should be checked by build testing.
- Enabling only the core without any component or hardware interface is allowed but not operationally useful.
- Missing dependencies for out-of-file components would surface as link or compile errors when those symbols are selected.

## Test/Build Signals

- Configuration tests should cover `MOST=n`, `MOST=m`, and `MOST=y`, plus module/built-in combinations for USB, cdev, and sound.
- `MOST_CDEV=m` should result in the character-device component module being built through the corresponding Makefile entry.
- `MOST_SND=y/m` should pull in `SND_PCM` and build the sound module when its source is present.
