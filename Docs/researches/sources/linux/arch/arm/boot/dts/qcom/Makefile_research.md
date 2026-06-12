# Research: sources/linux/arch/arm/boot/dts/qcom/Makefile

## Purpose
This makefile enumerates Qualcomm ARM DTBs across APQ, IPQ, MSM, MDM, and SDX families. It is the build-time manifest for a wide range of legacy and still-relevant 32-bit Qualcomm boards.

## Important APIs/Data Structures
The file uses a single `dtb-$(CONFIG_ARCH_QCOM) += ...` list. The list itself is substantial and spans phones, tablets, routers, reference platforms, and modem boards.

## Control Flow
If `CONFIG_ARCH_QCOM` is set, Kbuild appends every listed target into the DTB build graph. The actual per-board device-tree compilation is then handled uniformly by the DTS build rules.

## Dependencies
Dependencies include the named DTS files, the Qualcomm ARM architecture option, and shared Qualcomm `.dtsi` hierarchies outside this file. The file itself does not recurse into subdirectories or define overlay pairings.

## Integration Points
It integrates with ARM multi-platform kernel builds and with downstream artifact packaging that needs a broad Qualcomm DTB set. For maintainers, this is also the visible contract of which Qualcomm ARM boards build in-tree.

## Risks
Long vendor-wide lists are prone to stale entries, accidental omissions, and uneven test coverage across products. Since most breakage only appears when a specific DTS is built or booted, unnoticed regressions can persist if CI does not cover the full matrix.

## Test/Build Signals
`make ARCH=arm dtbs` with `CONFIG_ARCH_QCOM=y` is the direct build signal. Real confidence depends on at least spot-booting representative boards from each major Qualcomm subfamily in the list.
