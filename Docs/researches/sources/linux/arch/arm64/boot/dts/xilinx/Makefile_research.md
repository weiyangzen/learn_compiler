# Research: sources/linux/arch/arm64/boot/dts/xilinx/Makefile

## Purpose
This Makefile defines the Xilinx/AMD arm64 DTB build set for ZynqMP and a Versal Net target, including several SOM-plus-carrier overlay compositions.

## Important APIs/data structures
It uses standard `dtb-$(CONFIG_ARCH_ZYNQMP) += ...` lines for base DTBs, plus many `*-dtbs := <som>.dtb <carrier>.dtbo` tuples that generate derived DTBs for specific module/carrier combinations such as K24/K26 systems on SCK boards.

## Control flow
Kbuild evaluates `CONFIG_ARCH_ZYNQMP`, compiles the base DTBs and DTBOs, and emits combined DTBs for each declared SOM/carrier pairing.

## Dependencies
It depends on the Xilinx DTS and overlay sources, on overlay-capable dtc operation, and on the ZynqMP architecture config symbol.

## Integration points
This file integrates ZynqMP reference boards, Avnet boards, SOM modules, and carrier-card overlays into the arm64 `dtbs` workflow.

## Risks
The derived target names encode module and carrier revisions, so naming consistency is critical. An incorrect tuple can still compile while expressing the wrong hardware pairing.

## Test/build signals
Signals include successful generation of both the base `zynqmp-*` DTBs and the composed SOM-plus-carrier outputs listed here.
