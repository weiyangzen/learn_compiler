# Research: sources/linux/drivers/net/ethernet/microsoft/Makefile

## Purpose
This makefile connects the Microsoft Ethernet vendor directory to the MANA driver subdirectory.

## Important APIs/data structures
The only build rule is `obj-$(CONFIG_MICROSOFT_MANA) += mana/`. It makes the `mana/` subdirectory conditional on the MANA Kconfig symbol.

## Control flow
Kbuild evaluates the `obj-*` assignment. When `CONFIG_MICROSOFT_MANA` is unset, no Microsoft MANA objects are visited from this file. When it is built-in or module, Kbuild descends into `mana/`.

## Dependencies
This file depends on the `MICROSOFT_MANA` symbol defined in the adjacent Kconfig file and on the presence of `sources/linux/drivers/net/ethernet/microsoft/mana/Makefile`.

## Integration points
It is the vendor-level integration point between the Ethernet driver build and the MANA-specific object list. It does not name individual source files; that responsibility is delegated to the subdirectory makefile.

## Risks
The main risk is symbol drift: if Kconfig renames or splits `MICROSOFT_MANA`, this makefile must follow. Another risk is accidental omission of the `mana/` directory from builds even when source files compile individually.

## Test/build signals
With `CONFIG_MICROSOFT_MANA=m`, Kbuild should descend into `mana/` and produce the `mana` module. With the symbol unset, this directory should contribute no objects.
