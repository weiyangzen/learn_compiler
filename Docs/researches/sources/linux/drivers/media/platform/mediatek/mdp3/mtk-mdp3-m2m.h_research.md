# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.h

## Purpose
Declares the MDP3 mem2mem context and public device registration hooks. It is the boundary between the core probe/release code and the V4L2 mem2mem implementation.

## Important APIs/Data Structures
`MDP_MAX_CTRLS`, `MDP_M2M_SRC`, `MDP_M2M_DST`, and `MDP_M2M_MAX` size control and frame-count arrays. `struct mdp_m2m_ctrls` stores transform controls. `struct mdp_m2m_ctx` stores file-handle state, control handler, mem2mem context, per-direction frame counters, current frame parameters, and a context mutex. Public functions are `mdp_m2m_device_register`, `mdp_m2m_device_unregister`, and `mdp_m2m_job_finish`.

## Control Flow
The header has no executable flow, but it defines the state object used by open, streaming, device-run, and completion paths. `curr_param` is the central per-context payload that moves through format negotiation, VPU planning, and CMDQ submission.

## Dependencies
Includes V4L2 controls plus the MDP3 core, VPU, and regs headers. This makes the context aware of `struct mdp_dev`, `struct mdp_frameparam`, and the state bits used by the regs and mem2mem logic.

## Integration Points
`mtk-mdp3-core.c` calls registration/unregistration. `mtk-mdp3-regs.c` receives `struct mdp_m2m_ctx` for crop validation. Completion from command execution returns through `mdp_m2m_job_finish`.

## Risks
Because `struct mdp_m2m_ctx` embeds `mdp_frameparam`, changes to frame parameter layout affect every open file instance. The enum assumes exactly source and destination counters; multi-output expansion would require broader changes. `ctx_lock` is the queue lock and must be held consistently by vb2 users.

## Test/Build Signals
Compile-time signal is successful inclusion across core, m2m, and regs objects. Runtime signal is one context allocated per open, stable frame counters during streaming, and clean release of controls and mem2mem context.
