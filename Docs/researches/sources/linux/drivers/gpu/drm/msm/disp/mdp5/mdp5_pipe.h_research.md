# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.h

## Purpose
`mdp5_pipe.h` declares the MDP5 source-pipe abstraction and the atomic state that maps hardware pipes to DRM planes. It is the resource contract used by plane atomic checks and register programming.

## Important APIs/Data Structures
`SSPP_MAX` defines the source-pipe array size from the last cursor pipe enum. `struct mdp5_hw_pipe` stores index, name, `enum mdp5_pipe`, register offset, caps, CTL flush mask, and packed SMP block counts. `struct mdp5_hw_pipe_state` maps each pipe index to its owner plane. Public functions are `mdp5_pipe_assign()`, `mdp5_pipe_release()`, and `mdp5_pipe_init()`.

## Control Flow
The header supports the flow where KMS initialization creates pipe descriptors, plane atomic checks reserve or release them in `mdp5_global_state`, and atomic update code programs the selected pipe registers. The packed `blkcfg` field follows the same state from SMP calculation through assignment and commit.

## Dependencies
The header requires DRM plane and atomic-state types and MDP5 generated pipe enums. Capability bits and CTL flush-mask semantics are supplied by MDP common and MDP5 code that includes this header.

## Integration Points
`struct mdp5_hw_pipe_state` is embedded in `struct mdp5_global_state`. `mdp5_plane_state` stores pointers to `mdp5_hw_pipe` for the left and right side of a plane. CTL code uses pipe flush masks produced at initialization.

## Risks
`SSPP_MAX` is locally derived because the generated XML header lacks a dedicated maximum; new enum ordering could break array sizing. The packed block configuration uses byte lanes for Y/U/V-style clients, so producers and consumers must agree on that encoding.

## Test/Build Signals
Compile coverage should catch enum or prototype drift. Runtime validation includes atomic-state dumps showing correct pipe ownership and no out-of-bounds access when all supported pipe types are constructed.
