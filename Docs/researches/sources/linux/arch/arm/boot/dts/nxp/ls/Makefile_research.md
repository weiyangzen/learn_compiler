# Research: sources/linux/arch/arm/boot/dts/nxp/ls/Makefile

## Purpose
This makefile registers LS1021A-family DTBs and DT overlay combinations for NXP Layerscape ARM builds. It is the build-time index for base boards plus display-oriented overlay-derived outputs.

## Important APIs/Data Structures
It uses `dtb-$(CONFIG_SOC_LS1021A)` for base artifacts and custom `*-dtbs += base.dtb overlay.dtbo` variables for composite overlay targets. The explicit `... += derived.dtb` lines expose overlay-applied outputs as first-class build targets.

## Control Flow
When `CONFIG_SOC_LS1021A` is enabled, Kbuild adds the listed base and derived DTBs. Overlay helper variables describe how a base DTB and a `.dtbo` combine into a generated `.dtb`.

## Dependencies
Dependencies include the LS1021A DTS/DTSO sources, overlay-aware Kbuild rules, and the `CONFIG_SOC_LS1021A` symbol. It also assumes consistent naming between helper variables and final emitted DTB names.

## Integration Points
The file plugs into the ARM DTS build tree and is relevant to board vendors shipping alternate display configurations from one base board description. Downstream packaging can select either the base or the overlay-expanded DTBs.

## Risks
Overlay target naming is more fragile than plain DTB lists because the helper variable, base DTB, overlay file, and emitted DTB must all stay aligned. A mismatch can build the wrong composite image or quietly stop producing a variant board output.

## Test/Build Signals
`make ARCH=arm dtbs` with `CONFIG_SOC_LS1021A=y` should produce the base and overlay-derived DTBs. Build-only validation is stronger here than for plain lists because missing overlay sources usually fail deterministically.
