# Research: sources/linux/arch/arm/boot/dts/ti/keystone/Makefile

## Purpose
This makefile enumerates TI Keystone ARM DTBs. It is the board manifest for K2HK, K2L, K2E, and K2G evaluation platforms.

## Important APIs/Data Structures
It uses `dtb-$(CONFIG_ARCH_KEYSTONE) += ...` with five DTB targets. The target names encode the Keystone SoC variant and board form factor.

## Control Flow
Kbuild conditionally appends the DTB list when the Keystone ARM config is enabled and then compiles each DTS source. No extra flags or overlay rules are present.

## Dependencies
Dependencies include the referenced DTS files and `CONFIG_ARCH_KEYSTONE`. These board files typically rely on shared Keystone `.dtsi` content maintained elsewhere.

## Integration Points
The makefile is invoked through TI’s parent DTS makefile and is the main integration point for Keystone boards into ARM DTB builds. It also documents the supported upstream board set.

## Risks
As with other small manifests, the main risk is forgetting to update it when board support changes. Limited active hardware coverage for Keystone can also let DTS regressions linger.

## Test/Build Signals
The build signal is successful compilation of all listed Keystone DTBs. Hardware boot or at least bootloader-to-kernel smoke tests on a K2G/K2x board are the stronger runtime signals.
