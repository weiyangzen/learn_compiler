# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c

## Purpose

This file implements NBIO 7.4 support for Arcturus/Aldebaran-class hardware. It covers HDP remapping, revision and memory-size access, SDMA/VCN/IH doorbells, doorbell apertures and interrupts, interrupt-host setup, light-sleep state, RAS controller and ATHUB no-BIF-ring handling, RAS error counting, ASPM/LTR programming, initialization quirks, and MMIO remap selection.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_4_funcs`: exported NBIO operations.
- `const struct nbio_hdp_flush_reg nbio_v7_4_hdp_flush_reg`: HDP flush masks.
- `struct amdgpu_nbio_ras nbio_v7_4_ras`: RAS block and interrupt callbacks.
- `const struct amdgpu_ras_block_hw_ops nbio_v7_4_ras_hw_ops`: exposes `query_ras_error_count`.
- Local Aldebaran register/mask definitions for strap, doorbell interrupt, VCN1 doorbell, and RAS status differences.

## Control Flow

Generic setup calls through `nbio_v7_4_funcs`. Doorbell code handles nonconsecutive SDMA register locations, including an Aldebaran-specific SDMA4 offset, and chooses VCN1 registers differently for Aldebaran. `init_registers` clears BACO dummy/en bits for NBIO IP 7.4.4 when not a VF.

RAS controller handling reads the BIF doorbell interrupt control register, chooses Aldebaran aliases when needed, clears controller status, optionally harvests RAS counts, logs counts, and calls `amdgpu_ras_global_ras_isr`. ATHUB handling clears its status and also calls the global RAS ISR. IRQ initialization registers controller and ATHUB source IDs with `SOC15_IH_CLIENTID_BIF`. ASPM programming is skipped for IP 7.4.4 and otherwise follows the standard PCIe disable-program-enable sequence.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_4.h`, `amdgpu_ras.h`, NBIO 7.4 offsets/masks/SMN headers, NBIF 7.4 IRQ source IDs, and KFD ioctl definitions.
- Uses SOC15, PCIe, field, RAS, IRQ, and SR-IOV helpers.
- Depends on `CHIP_ALDEBARAN`, `amdgpu_ip_version`, `adev->nbio.ras_if`, `amdgpu_ras_find_obj`, `amdgpu_ras_get_context`, and `amdgpu_nbio_ras_late_init`.

## Integration Points

- Installed into `adev->nbio.funcs` and `adev->nbio.ras` for NBIO 7.4 devices.
- RAS block advertises `"pcie_bif"` as `AMDGPU_RAS_BLOCK__PCIE_BIF` with multi-uncorrectable error type.
- HDP flush masks integrate with common HDP flush operations.
- Doorbell interrupt enable callback can be used by common doorbell interrupt management.
- RAS IRQ callbacks integrate with AMDGPU IRQ source registration and no-BIF-ring interrupt polling.

## Risks

- Local duplicate and temporary register definitions increase drift risk against generated headers.
- Aldebaran-specific aliases make wrong `asic_type` classification dangerous.
- `nbio_v7_4_update_medium_grain_clock_gating` is a TODO, yet `get_clockgating_state` still reports MGCG based on PCIe state.
- RAS count handling depends on `obj`, `ras`, and `err_data` being valid; the function guards some but not all surrounding assumptions.
- Process callbacks are dummy because the BIF ring is disabled; the no-BIF-ring path must remain active.

## Test/Build Signals

- Build should resolve local Aldebaran masks, NBIF 7.4 source IDs, and RAS helpers.
- RAS tests should inject controller and ATHUB events, verify clear bits are written, counts are harvested, and global ISR dispatch occurs.
- Doorbell tests should cover SDMA instances beyond 1, Aldebaran SDMA4, VCN0/VCN1, and IH size 8.
- ASPM tests should verify IP 7.4.4 skips programming while earlier variants program LTR/ASPM.
