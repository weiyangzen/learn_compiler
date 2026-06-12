# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c

## Purpose

This file provides a partial KFD-to-KGD callback table for base GFX12 hardware. It focuses on interrupt setup, queue register dumping, SDMA register dumping, wave control, debugger trap controls, address watches, and SDMA doorbell extraction.

## Important APIs/Data Structures

- `lock_srbm()`, `unlock_srbm()`, `acquire_queue()`, and `release_queue()` select per-MEC/pipe/queue register windows.
- `init_interrupts_v12()` programs interrupt routing for a pipe and instance.
- `get_sdma_rlc_reg_offset()` computes SDMA register offsets for dump and doorbell operations.
- `hqd_dump_v12()` and `hqd_sdma_dump_v12()` snapshot compute and SDMA queue registers.
- `wave_control_execute_v12()` writes wave-control command registers.
- `kgd_gfx_v12_enable_debug_trap()`, `disable_debug_trap()`, `validate_trap_override_request()`, trap mask mappers, `set_wave_launch_trap_override()`, `set_wave_launch_mode()`, `set_address_watch()`, and `clear_address_watch()` implement debugger operations.
- `gfx_v12_kfd2kgd` exports the supported callback subset.

## Control Flow

- KFD calls into `gfx_v12_kfd2kgd`; only callbacks present in the table are supported by this file.
- Dump paths acquire the target queue register context, read selected HQD or SDMA registers into a diagnostic buffer, and release the context.
- Wave control selects the target wave scope, writes command fields, and triggers hardware execution.
- Debugger flow validates trap override requests, maps trap masks between software and hardware representations, programs per-VMID debug registers, and manages TCP watch registers.

## Dependencies

- Depends on AMDGPU/KFD bridge headers, GFX12 register offset and mask headers, SOC helpers, and KFD ioctl UAPI constants.
- Uses AMDGPU MMIO helpers and SRBM selection macros.
- Depends on the `struct kfd2kgd_calls` contract for the partial callback table.

## Integration Points

- `gfx_v12_kfd2kgd` is consumed by KFD for GFX12 hardware support where the listed callbacks are sufficient or other paths are supplied elsewhere.
- Dump callbacks integrate with diagnostics and queue state inspection.
- Debug callbacks integrate with KFD debugger trap and watchpoint flows.

## Risks

- The callback table intentionally omits queue load/destroy, PASID/VMID mapping, and VM page table base callbacks present in older generations; upper layers must account for absent callbacks.
- Trap mask mapping is generation-specific and must stay aligned with debugger ABI expectations.
- Queue dump correctness depends on acquiring and releasing the right SRBM context.
- Address watch register programming is sensitive to watch id, address mask, and instance selection.

## Test/Build Signals

- Build signal: compilation validates GFX12 register definitions and the partial callback table.
- Runtime signal: interrupt setup, queue dumps, wave-control commands, trap enable/disable, trap override, wave launch mode, and address watch operations cover this file.
- Integration signal: KFD paths must handle NULL callbacks for unsupported operations without dereferencing them.
