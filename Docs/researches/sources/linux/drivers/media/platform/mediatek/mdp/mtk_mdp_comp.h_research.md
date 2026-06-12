# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.h

## Purpose
Declares the legacy MDP component abstraction and component clock-management APIs.

## Important APIs/Data Structures
Defines `enum mtk_mdp_comp_type` for RDMA, RSZ, WDMA, and WROT. `struct mtk_mdp_comp` stores list linkage, OF node, up to two clocks, and the component type.

## Control Flow
No executable flow exists. The header models how the core keeps a component list and toggles clocks through helper calls.

## Dependencies
Requires Linux list, device-node, and clock types through including translation units.

## Integration Points
Used by `mtk_mdp_core.c` for device discovery and by `mtk_mdp_comp.c` for implementation.

## Risks
The fixed two-clock array is a hardware assumption. Expanding component types requires updating DT matching in core code and clock behavior in the implementation.

## Test/Build Signals
Compile coverage comes through all MDP objects. Runtime probe should enumerate RDMA/RSZ/WDMA/WROT components without duplicate or missing list entries.
