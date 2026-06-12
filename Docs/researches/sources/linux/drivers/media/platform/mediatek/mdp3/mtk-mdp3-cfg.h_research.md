# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cfg.h

## Purpose
Declares exported MDP3 platform-driver data records and helper functions for converting between public component IDs and firmware inner IDs.

## Important APIs/Data Structures
Exports declarations for `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, and `mt8195_mdp_driver_data`. Declares `mdp_cfg_get_id_inner()`, `mdp_cfg_get_id_public()`, and `mdp_cfg_comp_is_dummy()`.

## Control Flow
No executable flow exists. Callers use these helpers during component context configuration and dummy-component filtering.

## Dependencies
Forward-declares `struct mdp_dev` and `enum mtk_mdp_comp_id`; includes Linux integer types.

## Integration Points
Implemented by `mdp_cfg_data.c` and included by CMDQ/component/core users.

## Risks
The helper declarations hide table lookup assumptions, including valid public ID ranges and nonzero inner IDs. Misusing them before `mdp_dev->mdp_data` is initialized will fail.

## Test/Build Signals
Compile coverage validates prototypes. Probe/component tests validate ID translation.
