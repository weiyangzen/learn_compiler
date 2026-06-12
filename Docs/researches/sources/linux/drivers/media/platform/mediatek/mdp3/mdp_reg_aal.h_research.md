# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_reg_aal.h

## Purpose
Defines MDP3 AAL register offsets and writable masks for command-queue programming.

## Important APIs/Data Structures
Constants cover enable, configuration, size, output size, output offset, and main configuration registers: `MDP_AAL_EN`, `MDP_AAL_CFG`, `MDP_AAL_SIZE`, `MDP_AAL_OUTPUT_SIZE`, `MDP_AAL_OUTPUT_OFFSET`, and `MDP_AAL_CFG_MAIN`, plus corresponding masks.

## Control Flow
No executable flow exists. `mtk-mdp3-comp.c` AAL ops use these constants during init, frame config, and sub-frame config.

## Dependencies
No includes; pure register-map header.

## Integration Points
Included by `mtk-mdp3-comp.c` and used through CMDQ register write macros.

## Risks
Incorrect masks can preserve or clobber reserved AAL bits. Output offset and size masks must match the packed SCP-generated values.

## Test/Build Signals
Compilation validates names. Runtime AAL path testing on MT8195-style pipelines validates register effects.
