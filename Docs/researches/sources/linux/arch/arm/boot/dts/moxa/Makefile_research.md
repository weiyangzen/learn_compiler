# Research: sources/linux/arch/arm/boot/dts/moxa/Makefile

## Purpose
Lists the DTB target for the Moxa Moxart platform.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_MOXART)` to publish `moxart-uc7112lx.dtb`.

## Control Flow
Kbuild includes the target when `CONFIG_ARCH_MOXART` is enabled.

## Dependencies
Depends on the board DTS file and generic ARM DTB build rules.

## Integration Points
This small leaf manifest connects the Moxa board into the wider ARM DTS recursion performed by the parent manifests.

## Risks
Single-board manifests can fall out of date easily if filenames or platform coverage change. There is little structure here to signal omissions beyond absent outputs.

## Test/Build Signals
A successful `make dtbs` on Moxart-enabled configs should produce `moxart-uc7112lx.dtb`.
