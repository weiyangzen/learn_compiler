# Research: sources/linux/arch/arm/boot/dts/unisoc/Makefile

## Purpose
This makefile declares the Unisoc/RDA ARM DTB targets in this subtree. It is a minimal manifest for two RDA8810PL Orange Pi boards.

## Important APIs/Data Structures
The core construct is `dtb-$(CONFIG_ARCH_RDA) += ...` with two DTB names. There are no overlays, flags, or recursion directives.

## Control Flow
Kbuild appends the board targets when `CONFIG_ARCH_RDA` is enabled and otherwise ignores them. Standard DTB compilation handles the rest.

## Dependencies
It depends on the two named DTS sources and the `CONFIG_ARCH_RDA` Kconfig symbol. Any shared Unisoc/RDA include files are transitive dependencies.

## Integration Points
This file plugs Unisoc’s ARM board support into the generic DTS build and serves as the visible list of upstream-supported RDA boards here.

## Risks
Low board count makes omissions easy to notice, but also means the architecture may receive little regular test coverage. Manifest drift remains the primary maintenance risk.

## Test/Build Signals
The direct signal is successful DTB generation for both Orange Pi targets. Runtime board boot tests are needed for confidence in modem, pinctrl, and peripheral descriptions.
