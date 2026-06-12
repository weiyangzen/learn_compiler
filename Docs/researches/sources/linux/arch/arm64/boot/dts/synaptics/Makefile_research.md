# Research: sources/linux/arch/arm64/boot/dts/synaptics/Makefile

## Purpose
This Makefile registers Synaptics Berlin-family DTBs for the arm64 build.

## Important APIs/data structures
It contains two `dtb-$(CONFIG_ARCH_BERLIN) += ...` entries and a brief family comment identifying the Berlin SoC scope.

## Control flow
With `CONFIG_ARCH_BERLIN` enabled, kbuild includes the two DTBs in the build graph.

## Dependencies
The file depends on the Berlin architecture symbol and the two DTS source files.

## Integration points
It is the bridge between the Synaptics DTS subtree and the generated boot DTB artifacts.

## Risks
There is little structural complexity here; the main risk is simply forgetting to update the list when boards are added or renamed.

## Test/build signals
Successful generation of `berlin4ct-dmp.dtb` and `berlin4ct-stb.dtb` is the expected signal.
