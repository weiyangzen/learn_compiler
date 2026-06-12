# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.h

## Purpose
`mdp5_kms.h` is the central internal header for the MDP5 display engine. It defines the MDP5 KMS object, shared atomic resource state, plane/CRTC/pipeline/encoder state structures, interface metadata, register access helpers, IRQ-bit helpers, and prototypes used across MDP5 pipes, mixers, CRTCs, encoders, planes, IRQ handling, CTL, and SMP code.

## Important APIs/Data Structures
`struct mdp5_kms` embeds `struct mdp_kms` and stores device pointers, hardware pipe/mixer/interface arrays, configuration, global private object, SMP and CTL managers, MMIO, clocks, resource lock, runtime-PM state, error IRQ handler, and enable count. `struct mdp5_global_state` contains `mdp5_hw_pipe_state`, `mdp5_hw_mixer_state`, and `mdp5_smp_state` for global atomic resource allocation. `struct mdp5_plane_state` tracks assigned left/right hwpipes, mixer stage, and dirtyfb needs. `struct mdp5_crtc_state` stores CTL, pipeline, IRQ masks, command-mode flag, and deferred-start behavior. Inline helpers provide `mdp5_read()`, `mdp5_write()`, `stage2name()`, `pipe2name()`, `pipe2nclients()`, `intf2err()`, `intf2vblank()`, and `lm2ppdone()`.

## Control Flow
The header does not execute control flow, but its structures define the flow used by implementation files. Atomic check paths acquire or duplicate `mdp5_global_state`, assign resources into its pipe/mixer/SMP substate, and later commit paths read the active global state. Register access flows through `mdp5_read()`/`mdp5_write()`, which validate that runtime resume has enabled the hardware. IRQ selection flows through helpers mapping interfaces and mixers to vblank, underflow, ping-pong, and writeback bits.

## Dependencies
The header depends on DRM core types, MSM KMS and driver types, the common MDP KMS header, MDP5 generated XML register definitions, MDP5 configuration, pipe, mixer, CTL, and SMP headers. Conditional DSI command-mode encoder prototypes depend on `CONFIG_DRM_MSM_DSI`.

## Integration Points
Every MDP5 implementation file includes or relies on this header for object layout and helper prototypes. It is the contract used by `mdp5_kms.c` to construct resources, by plane code to inspect pipe assignments, by CRTC and encoder code to program pipelines and interrupts, and by IRQ code to route MDP5 interrupt bits. The base `to_mdp5_kms()` and `to_mdp5_*_state()` macros enable safe container conversions from generic DRM/MSM objects.

## Risks
Array dimensions such as `hwpipes[SSPP_MAX]`, `hwmixers[8]`, and `intfs[5]` must match supported hardware descriptions. `stage2name()` and `pipe2name()` assume enum values map into initialized table entries. `intf2vblank()` special-cases DSI command mode and writeback, so incorrect interface mode propagation can break vblank delivery. Register helpers only warn on disabled hardware; callers still need correct PM sequencing.

## Test/Build Signals
Compiler coverage should catch mismatches against generated `mdp5.xml.h` enums and missing prototypes when optional DSI support changes. Runtime validation includes correct atomic-state dumps, readable pipe/stage names, correct vblank mask selection for video and command-mode DSI, and absence of register-access warnings during suspend/resume and atomic commits.
