# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.h

## Purpose
Declares the MDP3 CMDQ submission interface and command state structures.

## Important APIs/Data Structures
Defines `struct mdp_cmdq_param` with shared config, frame parameters, optional compose rectangles, user callback, callback data, and M2M context pointer. Defines `struct mdp_cmdq_cmd` with auto-release work, `cmdq_pkt`, event pointer, MDP device, callback data, copied components, context pointer, component count, and post-processing index. Declares `mdp_cmdq_send()`.

## Control Flow
No executable flow exists. Callers fill `mdp_cmdq_param` and call `mdp_cmdq_send()`; the implementation owns packet lifetime until callback release.

## Dependencies
Includes platform device, V4L2 rectangles, MediaTek CMDQ, and `mtk-img-ipi.h`.

## Integration Points
Used by MDP3 execution paths and implemented by `mtk-mdp3-cmdq.c`.

## Risks
Pointers in `mdp_cmdq_param` must remain valid during command preparation. Callback ownership is asynchronous, so consumers must not assume immediate completion after `mdp_cmdq_send()` returns.

## Test/Build Signals
Compile coverage and runtime CMDQ submission/callback tests validate this contract.
