# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c

## Purpose

This file provides the GFX12.1 variant of the KFD-to-KGD callback subset. It parallels the base GFX12 file but uses GFX12.1-specific instance-aware SRBM selection, interrupt setup, queue dumps, wave control, debugger trap handling, address watches, and SDMA doorbell extraction.

## Important APIs/Data Structures

- `lock_srbm()` and `unlock_srbm()` include an explicit instance parameter in the register selection flow.
- `acquire_queue()` and `release_queue()` select/release a queue for per-HQD register access.
- `init_interrupts_v12_1()` configures compute interrupt routing for a pipe and instance.
- `get_sdma_rlc_reg_offset()` maps SDMA engine/queue to register offsets for this variant.
- `hqd_dump_v12_1()` and `hqd_sdma_dump_v12_1()` collect compute and SDMA diagnostic register state.
- `wave_control_execute_v12_1()` issues wave control commands.
- Debugger helpers implement trap enable/disable, override validation, trap mask translation, wave launch mode, and watchpoint set/clear.
- `gfx_v12_1_kfd2kgd` exposes the supported callback subset.

## Control Flow

- KFD callback dispatch enters the partial `gfx_v12_1_kfd2kgd` table.
- Queue dump paths select the requested queue with instance-aware SRBM addressing, read registers into dump buffers, and release selection.
- Wave control and debugger functions program per-instance/per-VMID registers for wave commands, trap behavior, and watchpoints.
- The callback table leaves queue load/destroy and VM mapping operations absent, matching the limited role of this file.

## Dependencies

- Depends on AMDGPU/KFD bridge headers, GFX12.1 register offsets/masks, SOC helpers, and KFD ioctl UAPI constants.
- Uses AMDGPU register access and SRBM selection helpers.
- Depends on the common KFD callback-table contract.

## Integration Points

- `gfx_v12_1_kfd2kgd` is the generation-specific callback table for GFX12.1 KFD integration.
- Dump and debugger callbacks integrate with KFD diagnostics and debugging workflows.
- Instance-aware queue selection integrates with multi-instance hardware layouts.

## Risks

- Instance handling differs from base GFX12; using the wrong instance during lock/unlock can read or write the wrong queue state.
- NULL callbacks for unsupported operations must be handled safely by KFD.
- Debug trap and watchpoint register encodings are hardware-specific and easy to desynchronize from software masks.
- SDMA offset computation must match the variant's engine and queue layout.

## Test/Build Signals

- Build signal: compiling validates GFX12.1 register symbols and callback signatures.
- Runtime signal: queue dumps, SDMA dumps, interrupt setup, wave control, trap override, wave launch mode, and address watches should work on GFX12.1 hardware.
- Failure signal: incorrect instance selection appears as empty or mismatched queue dumps.
