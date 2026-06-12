# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.c

## Purpose
`amdgpu_vpe.c` implements the VPE 6.1 AMDGPU IP block. It handles VPE firmware loading, command buffer allocation, DPM programming, ring setup, packet emission, preemption, powergating, ring tests, reset support, and sysfs exposure of the supported reset mask.

## Important APIs/Data Structures
- `vpe_ip_funcs` and `vpe_v6_1_ip_block` register the VPE IP lifecycle.
- `vpe_ring_funcs` implements AMDGPU ring operations for VPE packets.
- Public helpers include `amdgpu_vpe_configure_dpm`, `amdgpu_vpe_psp_update_sram`, `amdgpu_vpe_init_microcode`, `amdgpu_vpe_ring_init`, `amdgpu_vpe_ring_fini`, `amdgpu_vpe_sysfs_reset_mask_init`, and `amdgpu_vpe_sysfs_reset_mask_fini`.
- DPM helpers compute fixed U1.8 ratios between selected VPE/SOC clock levels.
- Ring emitters cover NOP, indirect IB, fence, pipeline sync, register write/wait, VM flush, conditional execution, and preemption.

## Control Flow
Early init selects VPE 6.1 function tables based on VPE IP version, enables collaborate mode for 6.1.1, installs ring funcs, and sets register offsets. Software init allocates a GTT command buffer, initializes IRQ and ring state, loads firmware metadata, computes reset capability, and creates the reset-mask sysfs file. Hardware init ungates VPE power, loads microcode through the ASIC hooks, and starts the ring. Hardware fini cancels idle work, stops the ring, and gates power.

Ring use begins by cancelling delayed idle gating, ungating VPE if needed, and toggling the context indicator. Ring end schedules delayed work that gates VPE once no fences remain and, for old PM firmware, DPM level is back to zero. Packet emitters write VPE firmware command words into the ring, including collaborate-mode predicate packets where needed. Ring reset gates and ungates VPE around the generic reset helper.

## Dependencies
The file depends on firmware loading, PSP firmware load for SRAM updates, AMDGPU ucode metadata, VPE 6.1 ASIC hooks, SMU/DPM clock APIs, SOC15 TLB flush packet sizing, AMDGPU ring/IB/fence infrastructure, doorbells, writeback slots, and powergating callbacks.

## Integration Points
VPE integrates as an AMD IP block, as an AMDGPU scheduler ring of type `AMDGPU_RING_TYPE_VPE`, with MMHUB0 VM flushing, PM/DPM control through `amdgpu_dpm_enable_vpe`, PSP firmware loading, sysfs reset mask reporting, and generic AMDGPU ring reset/test paths.

## Risks
DPM configuration assumes valid VPE and SOC clock tables and can disable DPM if ratios are invalid. Collaborate mode writes a second doorbell offset and predicate packets, so doorbell layout and instance count must match hardware. Powergating is tied to delayed work and fence counts, making races possible around context start/end. Preemption polling uses `adev->usec_timeout` and returns errors if the trailing fence does not land. Firmware header parsing assumes the requested VPE firmware matches the expected header version.

## Test/Build Signals
Runtime signals include successful firmware request and PSP load registration, ring init/start, `test_ring` and `test_ib` passing with the `0xdeadbeef` writeback pattern, DPM programming logs or graceful DPM disable, reset mask sysfs file creation, powergating idle transitions, and successful VM flush packet emission on VPE jobs.
