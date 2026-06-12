# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.h

## Purpose
`amdgpu_vpe.h` defines the VPE IP block interface, register descriptor layout, function-pointer hooks, device state, helper macros, and exported entry points used by the VPE implementation and ASIC-specific VPE code.

## Important APIs/Data Structures
- `AMDGPU_MAX_VPE_INSTANCES` caps supported instances at 2.
- `struct vpe_funcs` is the ASIC hook table for register offsets, register setup, IRQ init, microcode init/load, and ring lifecycle.
- `struct vpe_regs` stores register offsets for queue pointers, preemption, DPM controls, and context indication.
- `struct amdgpu_vpe` stores the ring, trap IRQ source, hook table, register table, firmware metadata, command buffer BO/GPU/CPU addresses, idle work, context state, instance count, collaborate mode, and reset mask.
- Macro wrappers call optional `vpe_funcs` hooks with zero-return defaults.
- `vpe_v6_1_ip_block` is declared for IP block registration.

## Control Flow
The header itself does not execute high-level logic. Its wrappers define the call pattern used by `amdgpu_vpe.c`: callers can invoke `vpe_ring_start`, `vpe_load_microcode`, or similar hooks without repeatedly checking for NULL function pointers.

## Dependencies
The header depends on AMDGPU ring and IRQ types and the VPE 6.1 firmware interface. It assumes `struct amdgpu_device` contains an `amdgpu_vpe` instance whose ring and hook table are initialized during early IP setup.

## Integration Points
It is shared by generic VPE code and version-specific files such as `vpe_v6_1`. The exported helpers are used by AMDGPU IP setup, PSP firmware load, ring lifecycle, DPM setup, and sysfs reset-mask registration.

## Risks
Optional-hook wrappers silently return success when hooks are missing, which is useful for unsupported operations but can mask incomplete ASIC setup if the caller expected real hardware programming. Register offsets are data-driven through `struct vpe_regs`, so incorrect ASIC setup can make generic ring code access wrong registers.

## Test/Build Signals
Build signals include successful compilation of generic and ASIC-specific VPE code against the hook prototypes. Runtime signals include non-NULL hook installation in early init, valid register offsets, successful ring lifecycle calls through wrappers, and reset-mask sysfs behavior when `num_instances` is set.
