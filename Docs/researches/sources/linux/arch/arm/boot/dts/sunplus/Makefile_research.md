# Research: sources/linux/arch/arm/boot/dts/sunplus/Makefile

## Purpose
This makefile lists the Sunplus SP7021 DTB targets for ARM builds. It is a very small platform manifest for the SP7021 demo board.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_SOC_SP7021) += sunplus-sp7021-demo-v3.dtb`. Notably, the same assignment appears twice with the same target.

## Control Flow
When the SP7021 config is enabled, Kbuild appends the target list. Because the target is duplicated, the build system must tolerate repeated entries or effectively de-duplicate them downstream.

## Dependencies
It depends on `CONFIG_SOC_SP7021` and the presence of the `sunplus-sp7021-demo-v3.dts` source. The duplicate line suggests either harmless redundancy or an overlooked maintenance artifact.

## Integration Points
The makefile integrates into the ARM DTB build like any other vendor manifest. It is the single place controlling whether the Sunplus demo board DTS is built.

## Risks
The duplicated `dtb-$(CONFIG_SOC_SP7021)` line is the main visible risk: it may be benign, but it is unnecessary noise and can obscure whether the duplication is accidental. Small files like this also make unsupported boards easy to overlook if the subtree grows.

## Test/Build Signals
The build signal is successful DTB generation for `sunplus-sp7021-demo-v3.dtb`. A secondary signal is whether Kbuild emits duplicate-target warnings; runtime validation still requires board boot testing.
