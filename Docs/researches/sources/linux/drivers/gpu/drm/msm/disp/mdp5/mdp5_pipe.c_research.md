# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.c

## Purpose
`mdp5_pipe.c` manages dynamic assignment of MDP5 source pipes to DRM planes. It chooses suitable hardware pipes based on requested capabilities, supports optional source-split right pipes, coordinates SMP block allocation, and tracks pipe-to-plane ownership in shared atomic global state.

## Important APIs/Data Structures
The exported APIs are `mdp5_pipe_init()`, `mdp5_pipe_assign()`, and `mdp5_pipe_release()`. `struct mdp5_hw_pipe` stores pipe identity, register offset, caps, flush mask, and SMP block config. `struct mdp5_hw_pipe_state` stores `hwpipe_to_plane[]`. Assignment consults both old and new `mdp5_global_state` and may call `mdp5_smp_assign()`; release may call `mdp5_smp_release()`.

## Control Flow
Assignment acquires the new global state and then reads the existing global state under the same lock. It scans all available pipes, rejects pipes already used in either state, rejects pipes missing requested caps, and rejects cursor-capable pipes for non-cursor planes. Among candidates, it prefers the pipe with the fewest extra capabilities. For source split, it searches later pipes with identical caps and priority ordering to find a right pipe. If SMP exists, it allocates SMP blocks for the selected left pipe and stores the requested block configuration. Finally it records plane ownership for the left and optional right pipe. Release obtains the new global state, verifies ownership, releases SMP blocks for the pipe if needed, and clears the owner.

## Dependencies
This file depends on MDP5 KMS/global state definitions, DRM plane types, SMP helpers, CTL flush-mask helpers, and hardware pipe capability bits. It relies on `mdp5_get_global_state()` and `mdp5_get_existing_global_state()` from `mdp5_kms.c`.

## Integration Points
Plane atomic check calls `mdp5_pipe_assign()` when a plane becomes visible, changes required caps, changes source-split needs, or changes SMP block requirements. Plane disable and reallocation call `mdp5_pipe_release()`. The assigned pipe controls register programming in `mdp5_plane.c` and flush masks in CTL commits.

## Risks
The allocator intentionally avoids reusing pipes released in the same update because SMP registers are not fully double-buffered and vblanks may differ across CRTCs. This conservative rule can cause temporary allocation failures. Source-split right-pipe selection does not check old/new ownership for the candidate inside the inner loop, so correctness depends on candidate ordering and later assignment conditions. SMP plus two pipes per plane is explicitly unsupported and warned.

## Test/Build Signals
Runtime signals include successful plane enable/disable/reallocation, cursor-plane assignment only to cursor pipes, stable behavior when planes change scaling/YUV/flip caps, and correct SMP allocation failure reporting under pressure. Build signals include consistency with `SSPP_MAX`, generated pipe enums, and `mdp_ctl_flush_mask_pipe()`.
