# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.c

## Purpose
Owns legacy MDP component clock discovery, enable/disable, and device-node lifetime.

## Important APIs/Data Structures
Implements `mtk_mdp_comp_init`, `mtk_mdp_comp_deinit`, `mtk_mdp_comp_clock_on`, and `mtk_mdp_comp_clock_off` for `struct mtk_mdp_comp`.

## Control Flow
Init stores the OF node and component type, retrieves clocks by index, and treats RDMA as the only component needing two clocks. Clock-on iterates valid clocks with `clk_prepare_enable`; clock-off disables them in forward order.

## Dependencies
Depends on Linux OF clock APIs, `struct device_node`, common clock framework, and component types from `mtk_mdp_comp.h`.

## Integration Points
Called by `mtk_mdp_core.c` while scanning MDP sibling DT nodes and during runtime PM suspend/resume to toggle all component clocks.

## Risks
If a non-RDMA component later requires more than one clock, this code will stop after the first. Clock-on logs errors but continues to attempt later clocks and does not roll back already enabled clocks on partial failure.

## Test/Build Signals
Probe logs from `dev_err_probe` identify missing clocks. Runtime PM resume/suspend should show balanced clock enable/disable without clock framework warnings.
