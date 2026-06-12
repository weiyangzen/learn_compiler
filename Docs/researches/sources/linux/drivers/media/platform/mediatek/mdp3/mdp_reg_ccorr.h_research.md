# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_ccorr.h

## Purpose
Defines MDP3 CCORR register offsets and masks.

## Important APIs/Data Structures
Provides `MDP_CCORR_EN`, `MDP_CCORR_CFG`, `MDP_CCORR_SIZE` and their masks for enable, relay/configuration, and frame size programming.

## Control Flow
No executable flow exists. CCORR component operations initialize relay mode and program sub-frame size.

## Dependencies
No includes; pure register constants.

## Integration Points
Included by `mtk-mdp3-comp.c`.

## Risks
Size mask width must match hardware limits; malformed size programming affects downstream color correction or relay behavior.

## Test/Build Signals
Compile references and MT8183 CCORR pipeline tests are the main signals.
