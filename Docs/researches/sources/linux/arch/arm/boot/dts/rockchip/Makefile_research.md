# Research: sources/linux/arch/arm/boot/dts/rockchip/Makefile

## Purpose
This makefile enumerates Rockchip ARM DTBs for older RK3xxx/RK32xx families plus newer RV11xx parts that still live under the 32-bit ARM tree. It defines what the ARM DTB build produces for Rockchip boards here.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_ROCKCHIP) += ...` with a large flat target list. The target names themselves encode SoC family and board identity.

## Control Flow
Kbuild conditionally appends the whole list based on `CONFIG_ARCH_ROCKCHIP`, then compiles the corresponding DTS files. There are no per-target flags or overlay helper variables in this file.

## Dependencies
It depends on the existence of each Rockchip DTS file and on the Rockchip ARM architecture symbol. Shared SoC `.dtsi` files, PMIC descriptions, and clock/reset includes are transitive dependencies outside this manifest.

## Integration Points
The makefile sits on the boundary between Rockchip board descriptions and generic ARM DTB packaging. It is also the practical checklist for which Rockchip boards are expected to keep building in CI.

## Risks
The mixed presence of older and newer SoC families increases the chance of uneven maintenance and spotty runtime validation. Any forgotten target addition means a board DTS can remain unbuilt even if the source file exists and looks correct in review.

## Test/Build Signals
Successful `make dtbs` with Rockchip enabled is the first signal. Useful follow-up signals are boot tests across at least one board per major SoC family in the list.
