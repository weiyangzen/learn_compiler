# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si.c

## Purpose
`si.c` is the Southern Islands common ASIC support file for AMDGPU. It wires SI-era ASIC callbacks, chip-specific golden register programming, reset behavior, PCIe/ASPM handling, BIOS access, UVD/VCE clock programming, video codec capability reporting, and IP block registration for Tahiti, Pitcairn, Verde, Oland, and Hainan.

## Important APIs/data structures
- Exports `si_set_ip_blocks(struct amdgpu_device *adev)`, the entry point that adds SI common, GMC, IH, GFX, SDMA, SMU, display, UVD, and VCE IP blocks according to `adev->asic_type`.
- Defines `si_common_ip_block` and `si_common_ip_funcs` for the AMDGPU IP lifecycle.
- Defines `si_asic_funcs`, including BIOS readers, register reads, reset, PCIe helpers, HDP flush/invalidate, UVD/VCE clock setters, and video codec query callbacks.
- Contains many chip-specific golden register arrays and RLC/MGCG/CGCG initialization tables consumed by `amdgpu_device_program_register_sequence`.
- Maintains `si_allowed_read_registers`, a whitelist for debug register reads, with special handling for indexed GRBM registers and cached tile/RB configuration values.

## Control flow
Early init installs indirect register accessors for SMC, PCIe, PCIe port, and UVD context spaces, stores `si_asic_funcs`, reads the revision ID, and selects clock/power-gating capability flags per chip. Hardware init fixes PCIe max read request size, programs golden registers, attempts PCIe gen2/gen3 enablement, and programs ASPM. Reset uses either PCI reset or SI PCI config reset; the config reset puts clocks into bypass, powers down SPLL, clears bus mastering, resets through PCI config space, waits for `CONFIG_MEMSIZE`, then restores scratch state. `si_set_ip_blocks` adds a different display/video stack for SI dGPU, Oland, and Hainan.

## Dependencies
This file depends on AMDGPU core structures and helpers, AtomBIOS, PCI helpers, register headers for SMU/GCA/OSS/GMC/DCE/BIF, and SI companion modules such as `si_ih`, `si_dma`, `gfx_v6_0`, `gmc_v6_0`, `si_dpm`, `uvd_v3_1`, and `vce_v1_0`. It uses Linux PCI, firmware, module, and delay facilities.

## Integration points
The most important integration surface is `amdgpu_device_ip_block_add`, which makes SI chips participate in the generic AMDGPU IP lifecycle. `adev->asic_funcs` exposes SI-specific operations to the rest of the driver. `adev->reg.*` function pointers route indirect register access. Display integration chooses virtual display, DC, or DCE IP blocks. UVD/VCE clock callbacks feed media IP blocks, and HDP callbacks are used by rings and memory management for coherency.

## Risks
Register programming is highly chip-specific; applying the wrong table can cause hangs or subtle power bugs. PCIe gen3 and ASPM programming touches both GPU and upstream bridge state and relies on timing loops. UVD/VCE PLL programming has timeout paths and special cases such as device `0x6780`. `si_need_full_reset` always requests full reset because soft reset is not supported here. The whitelisted register read path must preserve GRBM index selection or it can perturb shader-engine state.

## Test/build signals
Build coverage requires `CONFIG_DRM_AMDGPU` and SI support paths, plus conditional DC SI support for the display branch. Runtime signals include successful IP block init, golden register programming without hangs, BIOS read success, PCIe link speed logs, reset recovery logs, UVD/VCE clock timeout absence, and passing IB/ring tests after SI IP registration.
