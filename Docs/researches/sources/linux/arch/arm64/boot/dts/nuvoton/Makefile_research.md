# Research: sources/linux/arch/arm64/boot/dts/nuvoton/Makefile

## Purpose
This Makefile enumerates Nuvoton arm64 DTBs so they participate in the standard kernel `dtbs` build.

## Important APIs/data structures
It uses `dtb-$(CONFIG_ARCH_MA35)` and `dtb-$(CONFIG_ARCH_NPCM)` assignments to expose MA35D1 and NPCM845 evaluation-board images. The file itself is the data structure: a config-to-artifact mapping.

## Control flow
Kbuild conditionally appends the DTB names when the corresponding architecture symbols are enabled and then drives `dtc` on the referenced DTS inputs.

## Dependencies
Dependencies are the kbuild include chain, the architecture Kconfig symbols, and the source DTS files whose names map to these outputs.

## Integration points
It connects the Nuvoton DTS subtree to arm64 boot artifact generation and downstream packaging that expects these DTBs to exist.

## Risks
Small declarative files are easy to ignore during board bring-up, so the common risk is adding or renaming a DTS without updating this list. Because it spans two architecture families, an incorrect config guard could also hide a valid board from builds.

## Test/build signals
The direct signal is whether `make ARCH=arm64 dtbs` produces `ma35d1-iot-512m.dtb`, `ma35d1-som-256m.dtb`, and `nuvoton-npcm845-evb.dtb` under the expected configs.
