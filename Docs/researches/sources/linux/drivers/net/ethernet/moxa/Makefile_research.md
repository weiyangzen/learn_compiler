# Research: sources/linux/drivers/net/ethernet/moxa/Makefile

## Purpose
This Makefile connects the MOXART Ethernet driver object to the kernel build system.

## Important APIs/data structures
The single build rule is `obj-$(CONFIG_ARM_MOXART_ETHER) += moxart_ether.o`. It maps the Kconfig symbol from `Kconfig` to the compiled object file.

## Control flow
When `CONFIG_ARM_MOXART_ETHER=y`, `moxart_ether.o` is linked into the kernel. When `CONFIG_ARM_MOXART_ETHER=m`, it is built as a loadable module. When unset, no object from this directory is built.

## Dependencies
The Makefile depends on the Kbuild `obj-*` convention and on the `ARM_MOXART_ETHER` symbol being defined by the local Kconfig file.

## Integration points
This is the build-system integration point for `moxart_ether.c`. It is reached through the parent Ethernet driver Makefile when the Moxa directory is included.

## Risks
The file is simple, but symbol or object-name drift would silently exclude the driver or break module builds. Adding more objects would need matching source files and Kconfig controls.

## Test/build signals
Build signals include `moxart_ether.o` appearing in built-in objects for `y`, a module for `m`, and no build attempt when `CONFIG_ARM_MOXART_ETHER` is unset.
