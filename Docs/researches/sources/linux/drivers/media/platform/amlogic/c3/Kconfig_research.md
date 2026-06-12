# Research: sources/linux/drivers/media/platform/amlogic/c3/Kconfig

## Purpose
This Kconfig file is the include hub for Amlogic C3 media pipeline components. It sources the ISP, MIPI adapter, and MIPI CSI-2 fragments.

## Important APIs/Data Structures
The file declares no symbols directly. Its important entries are `source "drivers/media/platform/amlogic/c3/isp/Kconfig"`, `source "drivers/media/platform/amlogic/c3/mipi-adapter/Kconfig"`, and `source "drivers/media/platform/amlogic/c3/mipi-csi2/Kconfig"`.

## Control Flow
Kconfig reaches this file through `amlogic/Kconfig`, then includes each C3 component fragment. The ISP fragment defines the `VIDEO_C3_ISP` symbol covered by this work item.

## Dependencies
Dependencies are specified in the child fragments. This file relies on the parent media platform menu and Amlogic include path.

## Integration Points
This file pairs with `amlogic/c3/Makefile`, which descends into the same component directories. It connects the Amlogic C3 ISP driver to the global media platform Kconfig hierarchy.

## Risks
The primary risk is source/build drift if a child Kconfig is added without a Makefile entry or vice versa. Since this file declares no constraints itself, child fragments must provide complete dependency coverage.

## Test/Build Signals
Kconfig parsing should expose `VIDEO_C3_ISP` and related C3 MIPI options through this include path. Compile-test builds should verify each child fragment has matching source directories.
