# Research: sources/linux/arch/arm64/boot/dts/microchip/Makefile

## Purpose
This Makefile registers Microchip arm64 DTB build targets with kbuild. It is the manifest that decides which Microchip board descriptions are emitted when the matching architecture configs are enabled.

## Important APIs/data structures
The key interface is the kbuild variable pattern `dtb-$(CONFIG_...) += ...`. The file groups targets by architecture family: `CONFIG_ARCH_LAN969X` for `lan9696-ev23x71a.dtb` and `CONFIG_ARCH_SPARX5` for the Sparx5 PCB variants, including eMMC-specific images.

## Control flow
There is no procedural shell logic. Kbuild evaluates the config guards, appends the listed DTBs into the global `dtbs` target, and then invokes `dtc` for the referenced source trees.

## Dependencies
It depends on the matching Kconfig symbols, the presence of the named `.dts` sources, and the generic `arch/arm64/boot/dts/Makefile` inclusion chain.

## Integration points
This file integrates Microchip board DTS files into the arm64 image build and into any distribution workflow that runs `make dtbs`.

## Risks
The main risk is list drift: renaming a DTS, adding a board without updating the Makefile, or forgetting to include a variant-specific image such as the eMMC forms. Because the file is only declarative, such mistakes usually surface late as missing artifacts.

## Test/build signals
Successful `make ARCH=arm64 dtbs` with the relevant configs is the direct signal. Expected outputs are the specific DTB filenames listed here; a missing output or "No rule to make target" error points back to this manifest.
