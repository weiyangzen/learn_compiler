# Research: sources/linux/drivers/media/usb/gspca/Makefile

## Purpose
`Makefile` maps GSPCA Kconfig symbols to kernel module targets and declares the object composition of the common GSPCA core and every chip-specific subdriver in this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_GSPCA) += gspca_main.o` builds the common GSPCA framework module.
- `obj-$(CONFIG_USB_GSPCA_BENQ) += gspca_benq.o`, `obj-$(CONFIG_USB_GSPCA_CONEX) += gspca_conex.o`, and `obj-$(CONFIG_USB_GSPCA_CPIA1) += gspca_cpia1.o` connect the listed subdrivers to their Kconfig symbols.
- `gspca_main-objs := gspca.o autogain_functions.o` links the shared autogain helpers into the core module.
- Each `gspca_* -objs` assignment maps a generated module name to one source object.
- Subdirectories `m5602/`, `stv06xx/`, and `gl860/` are included conditionally.

## Control Flow
Kbuild evaluates the `obj-*` lines according to active configuration symbols. For enabled targets, it builds the listed composite module from the matching `*-objs` assignment. For example, enabling `CONFIG_USB_GSPCA_CONEX` builds `gspca_conex.o` from `conex.o`, while enabling the framework builds `gspca_main.o` from both `gspca.o` and `autogain_functions.o`.

## Dependencies
- The Kconfig symbols defined in `sources/linux/drivers/media/usb/gspca/Kconfig`.
- Source files in the same directory and nested subdirectories.
- Kbuild composite-object semantics for module naming and linking.

## Integration Points
This file is the build counterpart to GSPCA's Kconfig menu. The common `gspca_main` module exports shared framework behavior used by subdrivers, and `autogain_functions.c` is linked there rather than into individual camera modules. The Benq, Conexant, and CPiA1 drivers are built as separate modules that register USB drivers using GSPCA core APIs.

## Risks
- Kconfig/Makefile drift can leave a visible option without a build target or a build target without a selectable option.
- Renaming a source file requires updating both the corresponding `*-objs` assignment and any Kconfig help text naming.
- Shared helpers linked only into `gspca_main` must remain exported if subdriver modules call them.

## Test/Build Signals
- `make M=drivers/media/usb/gspca` with selected symbols should produce `gspca_main`, `gspca_benq`, `gspca_conex`, and `gspca_cpia1` objects/modules.
- Enabling nested family symbols should recurse into the listed subdirectories.
- Link failures around autogain helpers indicate missing exports or incorrect module composition.
