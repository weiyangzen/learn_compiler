# Research: sources/linux/drivers/input/mouse/Makefile

## Purpose
This Makefile wires Linux input mouse drivers into Kbuild. It maps mouse-related `CONFIG_MOUSE_*` and `CONFIG_MOUSE_PS2_*` options to object files, and it defines aggregate objects for multi-file drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...` is the primary Kbuild API used to include drivers conditionally.
- `cyapatp-objs := cyapa.o cyapa_gen3.o cyapa_gen5.o cyapa_gen6.o` declares the Cypress APA trackpad driver as a composite object.
- `psmouse-objs := psmouse-base.o synaptics.o focaltech.o` establishes the base PS/2 mouse object, with more protocol modules appended through `psmouse-$(CONFIG_MOUSE_PS2_...)`.
- `elan_i2c-objs` plus conditional I2C/SMBus additions show the same composite-object pattern for Elan.

## Control Flow
There is no runtime control flow. At build time, Kbuild expands the enabled configuration symbols and links the selected objects into modules or built-in objects. PS/2 subdrivers such as ALPS and BYD are not standalone modules here; they are conditionally appended to `psmouse`.

## Dependencies
The file depends on kernel configuration symbols. The source files in this work item connect as follows: `amimouse.o`, `appletouch.o`, `atarimouse.o`, `bcm5974.o`, and `cyapatp.o` are direct mouse-driver objects, while `alps.o` and `byd.o` are optional parts of `psmouse.o`.

## Integration Points
The Makefile is the build integration point for all listed drivers. It also determines that `cyapa.c` is incomplete without generation-specific companions, and that `alps.c` and `byd.c` expose functions consumed by the PS/2 mouse core rather than declaring their own module entry points.

## Risks
Wrong object aggregation would silently change probe coverage: omitting a PS/2 subdriver removes protocol detection from `psmouse`, while omitting a `cyapatp` component can break generation-specific callbacks referenced by `cyapa.c` and `cyapa.h`.

## Test/Build Signals
Useful signals are Kbuild success for selected configurations, absence of unresolved symbols in composite objects, and expected module/object names for enabled configs: `appletouch`, `bcm5974`, `amimouse`, `atarimouse`, `cyapatp`, and the aggregate `psmouse` containing optional `alps` or `byd`.
