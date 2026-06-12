# Research: sources/linux/arch/arm/boot/dts/nxp/imx/Makefile

## Purpose
This Makefile is the i.MX device-tree build manifest for `arch/arm/boot/dts/nxp/imx`. Its job is to map SoC Kconfig selections such as `CONFIG_SOC_IMX1`, `CONFIG_SOC_IMX25`, `CONFIG_SOC_IMX27`, `CONFIG_SOC_IMX35`, and `CONFIG_SOC_IMX50` to the set of `.dtb` artifacts that should be produced. It also declares a smaller set of composite `*-dtbs` bundles that combine base trees and overlays.

## Important APIs/Data Structures
The main interface is the Kbuild variable pattern `dtb-$(CONFIG_...) += ...`, which conditionally appends DTB targets based on the enabled SoC. For the subset in this file, the relevant groups are:
- `CONFIG_SOC_IMX1` with `imx1-ads.dtb` and `imx1-apf9328.dtb`
- `CONFIG_SOC_IMX25` with six DTBs including `imx25-pdk.dtb`
- `CONFIG_SOC_IMX27` with six DTBs including `imx27-pdk.dtb`
- `CONFIG_SOC_IMX35` with two DTBs
- `CONFIG_SOC_IMX50` with `imx50-evk.dtb` and `imx50-kobo-aura.dtb`

The secondary structure is the `name-dtbs := base.dtb overlay.dtbo` convention, used here for `imx53-*` and several `imx6qdl-*` overlay bundles. That expresses a grouped build/install relationship rather than a standalone source file.

## Control Flow
There is no algorithmic runtime flow. The control flow is purely declarative:
1. Kconfig enables a SoC symbol.
2. Kbuild expands the matching `dtb-$(CONFIG_...)` assignments.
3. The selected `.dtb` and `.dtbo` targets become part of the device-tree build.
4. For `*-dtbs` group variables, Kbuild treats the grouped base tree and overlay as a combined artifact set.

Within this subset, the most direct branching occurs at the SoC-level target lists near the top of the file, where each family owns its board-specific DTBs.

## Dependencies
This file depends on the kernel build system understanding `dtb-*` and `*-dtbs` naming conventions. It also depends on the corresponding `.dts` and `.dtso/.dtso`-derived sources existing elsewhere under the same DTS hierarchy, although those sources are not part of this work item.

## Integration Points
The file integrates SoC enablement with board support packaging. For the subset in scope, it is the bridge between:
- SoC Kconfig symbols
- Board-level i.MX DTS sources named in the target lists
- Overlay packaging for the explicit `imx53` and `imx6qdl` bundle declarations

It also indirectly gates which pin-function headers matter during builds: enabling an SoC here causes that family's DTS sources to be compiled, and those DTS sources typically consume the matching `imx*-pinfunc.h` constants.

## Risks
The main risk is silent board coverage drift: adding or renaming a DTS without updating this manifest leaves the board unsupported in normal DTB builds. Overlay bundles add another maintenance hazard because both the base DTB and the `.dtbo` name must stay synchronized. The reuse of `imx53-qsb-hdmi.dtbo` in both `imx53-qsb-hdmi-dtbs` and `imx53-qsrb-hdmi-dtbs` is intentional-looking, but it is the kind of coupling that can break if board assumptions diverge.

## Test/Build Signals
This file has strong build-time signals and essentially no runtime signals of its own. Success is indicated by:
- the expected `.dtb` targets appearing when the relevant `CONFIG_SOC_IMX*` symbol is enabled
- overlay bundle expansion producing both base and overlay artifacts
- DT build failures surfacing immediately if a listed target is missing or malformed

Because the file is declarative, the most meaningful validation is a DT build for each enabled SoC family in the list.
