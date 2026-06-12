# Research: sources/linux/arch/arm/boot/dts/socionext/Makefile

## Purpose
This makefile lists DTBs for Socionext Milbeaut and UniPhier ARM platforms. It is a compact per-vendor manifest split across two independent architecture families.

## Important APIs/Data Structures
The file uses `dtb-$(CONFIG_ARCH_MILBEAUT)` for the Milbeaut EVB and `dtb-$(CONFIG_ARCH_UNIPHIER)` for multiple UniPhier reference boards. The grouped lists are the core data.

## Control Flow
Kbuild resolves the two config guards separately and emits the associated DTBs. There is no overlay assembly or additional rule customization.

## Dependencies
Dependencies include the listed DTS files and the respective architecture config symbols. The UniPhier portion also depends on shared SoC `.dtsi` content elsewhere in the vendor subtree.

## Integration Points
This file integrates with ARM multi-platform DTB builds and cleanly scopes support by Socionext subfamily. It is the obvious maintenance touchpoint for adding new Milbeaut or UniPhier boards.

## Risks
Because two unrelated subfamilies share one file, changes can be reviewed too coarsely and miss family-specific implications. Low board counts also mean missing a manifest update has a direct effect on visible support.

## Test/Build Signals
Successful `dtbs` output under the relevant configs is the immediate signal. Runtime validation should include at least one Milbeaut and one UniPhier board.
