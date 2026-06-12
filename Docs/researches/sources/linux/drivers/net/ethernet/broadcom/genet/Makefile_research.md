# Research: sources/linux/drivers/net/ethernet/broadcom/genet/Makefile

## Purpose

This Makefile wires the Broadcom GENET Ethernet driver into the Linux kernel build. It selects the `genet.o` module/object when `CONFIG_BCMGENET` is enabled and declares which translation units are linked into that driver object.

## Important APIs/Data Structures

- `obj-$(CONFIG_BCMGENET) += genet.o` is the Kbuild selector. The GENET driver is built only when the BCMGENET configuration option resolves to built-in or module.
- `genet-objs := bcmgenet.o bcmmii.o bcmgenet_wol.o` defines the component objects linked into `genet.o`.
- The SPDX line declares the file license as `GPL-2.0-only`.

There are no C APIs or data structures in this file; its data model is Kbuild object composition.

## Control Flow

At build time, Kbuild evaluates `CONFIG_BCMGENET`:

1. If the option is disabled, no `genet.o` target is added from this directory Makefile entry.
2. If the option is enabled as built-in or module, Kbuild creates the `genet.o` composite from `bcmgenet.o`, `bcmmii.o`, and `bcmgenet_wol.o`.
3. The resulting object is linked according to the broader kernel build mode selected by the configuration.

There is no runtime control flow in the Makefile itself.

## Dependencies

- Depends on the kernel Kbuild system and the `CONFIG_BCMGENET` configuration symbol.
- Depends on the source files that produce `bcmgenet.o`, `bcmmii.o`, and `bcmgenet_wol.o` being present in the same driver directory.
- The linked object composition implies internal dependencies among the main GENET driver, Broadcom MII support, and wake-on-LAN support.

## Integration Points

- Integrates with the parent Broadcom Ethernet driver build through Kbuild's recursive directory processing.
- Integrates with kernel configuration through `CONFIG_BCMGENET`.
- Integrates the GENET subcomponents into one driver object named `genet.o`, making the main MAC logic, MII/PHY support, and WoL support available as a single build product.

## Risks

- Omitting a required object from `genet-objs` can produce link errors or missing runtime functionality.
- Adding an object unconditionally here ties it to every BCMGENET build, so optional feature code should be guarded in source or split behind appropriate Kbuild conditionals.
- Renaming any component source without updating this Makefile breaks the driver build.
- Because this is a composite object definition, symbol visibility and initialization order are controlled by the compiled C files, not by this Makefile.

## Test/Build Signals

- Build with `CONFIG_BCMGENET=y` should link `genet.o` into the kernel image from `bcmgenet.o`, `bcmmii.o`, and `bcmgenet_wol.o`.
- Build with `CONFIG_BCMGENET=m` should produce the corresponding loadable module through the same composite object list.
- Build with `CONFIG_BCMGENET` unset should not attempt to build these GENET objects from this Makefile entry.
- Linker errors referencing missing GENET, MII, or WoL symbols are the main signal that this object list is incomplete or inconsistent with the source files.
