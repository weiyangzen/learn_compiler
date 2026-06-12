# Research: sources/linux/arch/arm64/boot/dts/renesas/Makefile

## Purpose
This Makefile is the central Renesas arm64 DTB and DTBO manifest. It covers a wide range of RZ/G, R-Car, RZ/V, and related board variants, including many overlay application tests.

## Important APIs/data structures
The important structures are plain `dtb-$(CONFIG_ARCH_...) += ...` assignments for base DTBs and DTBOs, `*-dtbs := <base>.dtb <overlay>.dtbo` tuples for derived outputs, and occasional target-specific flags such as `DTC_FLAGS_r8a779g3-sparrow-hawk += -Wno-spi_bus_bridge`. The file also includes overlay-only artifacts such as panel, camera, fan, PMOD, storage, and display expansions.

## Control flow
Kbuild conditionally collects the board and overlay outputs per Renesas architecture symbol. For every `-dtbs` tuple it builds a composed DTB by applying one overlay or a small overlay set to the base tree.

## Dependencies
It depends on the large Renesas DTS subtree, dtc overlay support, and exact filename alignment across many board and accessory variants.

## Integration points
This file is the integration hub for Renesas arm64 boards, carrier overlays, evaluation-kit storage choices, and accessory expansions used for build-time validation.

## Risks
The size of the matrix is the main risk: it is easy to let overlay tests drift away from the base board they are supposed to validate. Target-specific warning suppression also needs scrutiny because it can hide binding issues if used too broadly.

## Test/build signals
Healthy signals are successful production of both base and derived DTBs under the relevant Renesas configs and stable overlay-application builds without dtc resolution errors.
