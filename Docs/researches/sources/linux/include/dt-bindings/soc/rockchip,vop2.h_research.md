# Research: sources/linux/include/dt-bindings/soc/rockchip,vop2.h

## Purpose
Defines device-tree SoC binding constants for Rockchip VOP2 display routing constants. The header gives DTS authors and drivers a shared numeric vocabulary for SoC-specific modes, domains, routes, or services.

## Important APIs/data structures
The public API is 11 preprocessor constants. Main namespaces are `ROCKCHIP_VOP2`; representative constants are `ROCKCHIP_VOP2_EP_RGB0`, `ROCKCHIP_VOP2_EP_HDMI0`, `ROCKCHIP_VOP2_EP_EDP0`, `ROCKCHIP_VOP2_EP_MIPI0`, `ROCKCHIP_VOP2_EP_LVDS0`, `ROCKCHIP_VOP2_EP_MIPI1`, `ROCKCHIP_VOP2_EP_LVDS1`, `ROCKCHIP_VOP2_EP_HDMI1`, `ROCKCHIP_VOP2_EP_EDP1`, `ROCKCHIP_VOP2_EP_DP0`, `ROCKCHIP_VOP2_EP_DP1`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through SoC-specific DTS properties and provider drivers that decode the numeric values for power domains, boot modes, protocol muxes, display routes, or firmware services.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
