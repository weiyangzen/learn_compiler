# Research: sources/linux/arch/arm64/boot/dts/rockchip/Makefile

## Purpose
This Makefile is the Rockchip arm64 DTB catalog. It drives a very large set of base board DTBs and overlay application test outputs across PX30, RK33xx, RK35xx, and RK3588-class hardware.

## Important APIs/data structures
The file uses `dtb-$(CONFIG_ARCH_ROCKCHIP) += ...` to declare base DTBs and stand-alone DTBOs, then `*-dtbs := <base>.dtb <overlay>.dtbo ...` tuples to generate derived DTBs that model real hardware combinations. The in-file comment documents the overlay testing convention explicitly.

## Control flow
Kbuild appends all Rockchip targets when `CONFIG_ARCH_ROCKCHIP` is set. For overlay tests it rebuilds the base with symbols and produces a synthetic DTB that reflects application of one or more overlays.

## Dependencies
Dependencies include the Rockchip DTS/DTBO source set, dtc overlay support, and exact naming parity between the manifest and the source filenames.

## Integration points
This file integrates both production DTBs and build-time validation combinations for Rockchip boards, display overlays, Wi-Fi modules, QNAP PCB revisions, PCIe modes, and demo add-ons.

## Risks
The overlay test section is the most fragile part because it couples a base board to realistic overlay stacks. A renamed overlay or a new hardware combination can compile out of sync if the tuple list is not maintained carefully.

## Test/build signals
Signals are successful Rockchip `dtbs` builds and generation of the derived overlay-application DTBs described in the comment block. Missing derived outputs usually mean an incomplete tuple declaration here.
