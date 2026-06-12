# Research: sources/linux/arch/arm/boot/dts/synaptics/Makefile

## Purpose
This file enumerates Synaptics Berlin-family ARM DTBs. It is the build manifest for a small set of Berlin2 and Berlin2CD/2Q based boards.

## Important APIs/Data Structures
The file uses a single `dtb-$(CONFIG_ARCH_BERLIN) += ...` list. The board names cover Sony NSZ, Chromecast, Steam Link, and a Marvell DMP platform because these SoCs have lineage across Marvell and Synaptics stewardship.

## Control Flow
Kbuild includes the listed DTBs when `CONFIG_ARCH_BERLIN` is enabled, then compiles them normally. The file adds no extra rule logic.

## Dependencies
It depends on the corresponding DTS sources and the Berlin architecture Kconfig. Shared SoC include files and bindings are transitive dependencies outside this makefile.

## Integration Points
The makefile plugs into ARM multi-platform DT builds and defines the supported Synaptics/Marvell Berlin board set. It is also the place to extend when another Berlin DTS is added.

## Risks
The vendor naming history can confuse maintenance ownership and make support boundaries less obvious. Otherwise the risks are the usual manifest risks: forgotten additions or stale target entries.

## Test/Build Signals
Successful DTB compilation under `CONFIG_ARCH_BERLIN` is the direct build signal. Functional confidence comes from booting representative Berlin-family hardware.
