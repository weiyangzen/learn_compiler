# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nv.c

## Purpose

This file implements the common IP block for Navi/NV-family AMDGPU devices. It wires ASIC callbacks, video codec capability reporting, DIDT and register-read helpers, reset selection and execution, doorbell index initialization, ASPM orchestration, SR-IOV mailbox setup, clock/power-gating entry points, and the common IP block lifecycle callbacks.

## Important APIs/Data Structures

- `const struct amdgpu_ip_block_version nv_common_ip_block`: exported common IP block descriptor.
- `static const struct amd_ip_funcs nv_common_ip_funcs`: lifecycle callbacks for early/late/software/hardware init, fini, suspend/resume, idle, clock-gating, and power-gating.
- `static const struct amdgpu_asic_funcs nv_asic_funcs`: ASIC-level callbacks for reset, register reads, clocks, doorbell indices, BACO, stable pstate, and codec queries.
- Video codec tables for Navi, Sienna Cichlid, SR-IOV Sienna Cichlid, Beige Goby, and Yellow Carp.
- `nv_grbm_select()` and register allowlist helpers for controlled debug register reads.

## Control Flow

`nv_common_early_init` first asks NBIO to set register remapping, installs PCIe/DIDT register accessors and ASIC callbacks, obtains revision IDs, and switches on GC IP version to set clock-gating, power-gating, and external revision values. In SR-IOV mode it initializes virtualization settings and mailbox IRQ funcs.

`nv_common_hw_init` applies optional NBIO PCIe workarounds, programs ASPM, initializes NBIO registers, remaps HDP registers when not VF, and enables the doorbell aperture. `late_init` handles SR-IOV mailbox IRQ acquisition and host-controlled video codec updates, then enables self-ring doorbells. Reset selection honors an explicit module reset method when valid; otherwise it chooses mode2, mode1, BACO, or PCI based on MP1 IP and BACO support.

Codec query checks whether all VCN instances are harvested, switches on UVD IP version, and returns encode/decode codec tables adjusted for SR-IOV and harvest state. Clock-gating state changes are applied only for selected NBIO versions and skip SR-IOV VFs.

## Dependencies

- Includes Linux firmware/slab/module/PCI headers, DRM AMDGPU UAPI, core AMDGPU headers, ATOMBIOS, IH, UVD/VCE, ucode, PSP, PCIe, SOC15, GMC/GFX/MMHUB/NBIO/HDP/Navi IH/GFX/SDMA/VCN/JPEG/VKMS/MXGPU/SMUIO headers.
- Depends on `adev->nbio.funcs`, `adev->hdp.funcs`, `adev->smuio.funcs`, `adev->gfx.funcs`, DPM reset/BACO helpers, PCI reset helpers, and SR-IOV virtualization helpers.
- Uses IP-version macros, ASIC flags, harvest masks, doorbell constants, and SOC15 register access macros.

## Integration Points

- The exported `nv_common_ip_block` is inserted into the AMDGPU IP block list for supported NV-family ASICs.
- It coordinates NBIO version-specific files by calling `adev->nbio.funcs` for remap, ASPM, doorbells, HDP, workarounds, and clock-gating.
- Integrates with KFD/user MMIO exposure through HDP register remap setup.
- Exposes video codec capabilities through the ASIC query callback used by userspace info IOCTLs.
- Integrates SR-IOV via `xgpu_nv_virt_ops`, mailbox IRQ registration, and host-provided codec updates.

## Risks

- The large GC IP switch in early init is easy to desynchronize from new ASIC IDs; unsupported versions return `-EINVAL`.
- Codec tables and harvest logic must match VCN instances and SR-IOV host updates, or userspace may receive wrong capabilities.
- Reset method selection mixes explicit module parameters, MP1 IP versions, and BACO support; wrong classification can choose a reset path the device cannot complete.
- `nv_common_get_clockgating_state` sets `*flags = 0` for SR-IOV VF but does not return immediately, so later HDP/SMUIO reads can still add flags.
- Several callbacks are TODO/stubs, including disabled BIOS read, UVD/VCE clock setters, and power-gating state changes.

## Test/Build Signals

- Build should validate all included IP headers and doorbell constants for the configured ASIC set.
- ASIC bring-up should test early init for each GC IP version branch and confirm expected CG/PG/external revision values.
- Reset tests should cover explicit mode1/mode2/BACO/PCI settings and auto selection by MP1 IP.
- SR-IOV tests should cover mailbox IRQ setup, codec table updates, and VF clock-gating behavior.
- Userspace codec-query tests should verify encode/decode tables for Navi1x, Sienna Cichlid, Beige Goby, Yellow Carp, and harvested VCN configurations.
