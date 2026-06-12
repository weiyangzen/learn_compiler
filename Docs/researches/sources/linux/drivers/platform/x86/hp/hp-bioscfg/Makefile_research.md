# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/Makefile

## Purpose

This Makefile assembles the HP BIOS Configuration Driver module from the core driver, WMI interface, and per-attribute-type implementations.

## Important APIs/Data Structures

- `obj-$(CONFIG_HP_BIOSCFG) := hp-bioscfg.o` names the module object.
- `hp-bioscfg-y` lists all linked objects: `bioscfg.o`, `biosattr-interface.o`, `enum-attributes.o`, `int-attributes.o`, `order-list-attributes.o`, `passwdobj-attributes.o`, `spmobj-attributes.o`, `string-attributes.o`, and `surestart-attributes.o`.

## Control Flow

There is no runtime control flow. Kbuild links all `hp-bioscfg-y` objects into one module when `CONFIG_HP_BIOSCFG` is enabled.

## Dependencies

The file depends on the public declarations in `bioscfg.h` being shared across all listed objects. The object list reflects the internal subsystem boundary between core initialization, setting transport, attribute families, SPM, and Sure Start.

## Integration Points

The parent `hp/Makefile` descends into this directory. The resulting module registers WMI and firmware-attributes interfaces from `bioscfg.c` and `biosattr-interface.c`.

## Risks

Missing one attribute object would compile the core but leave unresolved symbols or remove a sysfs attribute family. Object ordering is not a runtime ordering guarantee, so initialization order must remain explicit in C code.

## Test/Build Signals

`CONFIG_HP_BIOSCFG=m` should produce a single `hp-bioscfg.ko`. Link-time unresolved symbol errors are the main signal for stale prototypes or missing objects.
