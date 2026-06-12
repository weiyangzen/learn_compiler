# Research: sources/linux/drivers/atm/Makefile

## Purpose

This Makefile maps the `CONFIG_ATM_SOLOS` Kconfig symbol to the Solos PCI driver object.

## Important APIs And Data Structures

- `obj-$(CONFIG_ATM_SOLOS) += solos-pci.o` is the only build rule in the file.

## Control Flow

There is no runtime control flow. This file is purely the build-time composition layer for `drivers/atm`.

## Dependencies

- Directly depends on `CONFIG_ATM_SOLOS` from `drivers/atm/Kconfig`.
- Implicitly depends on `solos-pci.c` and its internal inclusion of `solos-attrlist.c`.

## Integration Points

- Connects the ATM Kconfig symbol to the actual driver object that enters the kernel or module build.
- Ensures the Solos driver is built as a single translation unit, with `solos-attrlist.c` consumed by inclusion rather than separate compilation.

## Risks

- The file is simple, but changing the object layout would matter because `solos-attrlist.c` is not compiled independently.
- Missing or incorrect symbol wiring would silently remove the only ATM driver in this subtree from the build.

## Test/Build Signals

- Successful builds with `CONFIG_ATM_SOLOS=y` or `m` are the main signal.
- There are no runtime signals attributable to this file itself.
