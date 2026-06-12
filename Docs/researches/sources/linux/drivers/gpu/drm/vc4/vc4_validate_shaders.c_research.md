# Research: sources/linux/drivers/gpu/drm/vc4/vc4_validate_shaders.c

## Purpose
Validates VC4 QPU shader BO contents before execution. The file is security-critical because VC4 lacks an IOMMU; invalid shader memory accesses could read or overwrite system memory through uniforms, TMU direct loads, or VPM DMA.

## Important APIs/Data Structures
`vc4_validate_shader()` returns `struct vc4_validated_shader_info` with uniform sizes, texture sample relocation metadata, thread usage, and uniform-address reset offsets. `struct vc4_shader_validation_state` tracks instruction pointer, TMU setup slots, branch targets, live clamp/immediate data, and uniform-address reset requirements.

## Control Flow
Validation first scans branches with `vc4_validate_branches()`, constraining branch form, delay slots, and targets. It then walks QPU instructions, resets state at branch targets, checks reads and writes, records texture samples, tracks clamp patterns, and verifies program termination after `QPU_SIG_PROG_END`. Failure unwinds allocated validation metadata.

## Dependencies
Depends on VC4 DRM types from `vc4_drv.h`, QPU bitfield definitions from `vc4_qpu_defines.h`, DRM debug logging, kernel allocation helpers, bitmaps, and GEM DMA object virtual addresses.

## Integration Points
The validator feeds relocation and uniform accounting used by VC4 submit validation. Texture sample records connect TMU writes to later uniform stream relocation. The immutable shader BO assumption is enforced by surrounding VC4 GEM/command-list code, not this file.

## Risks
Incorrect live-register, branch, or uniform-size accounting is a privilege boundary bug. Direct TMU validation only accepts a specific clamp pattern; compiler changes can break compatibility. The threaded-shader upper-register rule protects sibling QPU state and must remain conservative.

## Test/Build Signals
Build requires VC4 DRM/QPU definitions. Useful tests include malicious shaders with bad branch targets, undefined uniform reads, VPM DMA address writes, too many TMU parameters, unclamped direct TMU loads, and threaded shaders touching upper register-file halves.
