# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.h

## Purpose
`mdp5_mixer.h` declares the MDP5 layer-mixer resource model and its atomic ownership state. It provides the interface used by CRTC/pipeline setup to allocate and release hardware layer mixers.

## Important APIs/Data Structures
`struct mdp5_hw_mixer` stores the internal array index, display name, hardware LM id, capability bits, ping-pong id, DSPP id, and flush mask. `struct mdp5_hw_mixer_state` maps each mixer index to the CRTC currently owning it in an atomic state. Public functions are `mdp5_mixer_init()`, `mdp5_mixer_assign()`, and `mdp5_mixer_release()`.

## Control Flow
The header defines the state shape used by atomic state duplication in `mdp5_kms.c`. During atomic checks, callers pass a desired CRTC, caps, and optional right-mixer output pointer to `mdp5_mixer_assign()`. During disable or reconfiguration, callers pass a mixer to `mdp5_mixer_release()` so the next atomic state clears ownership.

## Dependencies
The declarations require DRM CRTC and atomic state types and `struct mdp5_lm_instance` from MDP5 configuration headers. Capability values come from `mdp_kms.h` and MDP5 hardware definitions via including code.

## Integration Points
This header is consumed by `mdp5_kms.h` and implementation files that manage MDP5 pipelines. Its state is embedded in `struct mdp5_global_state`, making mixer ownership part of the same private atomic object as pipe and SMP ownership.

## Risks
The fixed `hwmixer_to_crtc[8]` capacity must remain large enough for all MDP5 configurations represented by the driver. Callers must not treat a mixer pointer as owned unless the corresponding atomic assignment succeeded.

## Test/Build Signals
Compile-time signals are prototype consistency with `mdp5_mixer.c` and users in CRTC code. Runtime signals are correct mixer ownership in atomic debug output and absence of `WARN_ON()` from releasing unassigned mixers.
