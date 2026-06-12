# Research: sources/linux/arch/arm/boot/dts/nxp/Makefile

## Purpose
Acts as the NXP ARM DTS subtree dispatcher, splitting the vendor namespace into SoC-family subdirectories rather than enumerating DTBs directly.

## Important APIs/Data Structures
Its build structures are the `subdir-y` entries `imx`, `lpc`, `ls`, `mxs`, and `vf`.

## Control Flow
Kbuild recursively descends into each listed subdirectory during the ARM DTS build, and those child trees define the actual `dtb-*` target sets.

## Dependencies
Depends on the existence and correctness of the listed child directories and their subordinate makefiles. It also depends on Kbuild’s recursive handling of `subdir-y`.

## Integration Points
This file is the NXP fan-out node beneath the top-level ARM DTS manifest. It preserves separation between i.MX, Layerscape, LPC, MXS, and Vybrid-style trees while keeping them under one vendor root.

## Risks
A missing subdirectory entry silently disconnects an entire NXP SoC family from DTB builds. Because no direct targets appear here, problems show up as missing recursion or absent downstream artifacts rather than obvious local syntax errors.

## Test/Build Signals
Build logs should show recursion into the five listed subtrees, and DTB outputs should appear from each enabled family. Missing family outputs are the main signal that this dispatcher or one of its children is out of sync.
