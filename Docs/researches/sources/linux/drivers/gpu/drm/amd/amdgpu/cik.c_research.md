# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c

## Purpose
`cik.c` provides the common ASIC support layer for CIK-era AMD GPUs and APUs. It installs register accessors, ASIC callback functions, golden register programming, BIOS access, reset policy, clock programming, PCIe policy, video codec capabilities, and the per-chip IP block list.

## Important APIs/data structures
The exported APIs are `cik_srbm_select` and `cik_set_ip_blocks`; `cik_common_ip_block` is registered internally through that IP list. Important callback tables include `cik_asic_funcs` and `cik_common_ip_funcs`. The file defines video codec capability arrays, many chip-specific golden register arrays, `cik_allowed_read_registers`, `struct kv_reset_save_regs`, and indirect register accessors for PCIE, SMC, UVD context, and DIDT spaces.

## Control flow
Early init installs indirect register accessor callbacks, assigns `adev->asic_funcs`, reads revision IDs, and sets clock-gating and power-gating support flags per ASIC type. Hardware init programs golden registers under `grbm_idx_mutex`, enables PCIe Gen2/Gen3 when allowed, and programs ASPM. BIOS helpers read from disabled ROM paths or SMC ROM indexing. Reset selection chooses explicit module reset methods when supported, otherwise prefers BACO on supported dGPU chips and PCI config reset elsewhere; APUs skip full ASIC reset and have special Kaveri/Kabini register save/restore. Clock helpers compute ATOM dividers and program UVD/VCE SMC clock registers with timeout polling. `cik_set_ip_blocks` switches on ASIC type and adds common, GMC, IH, GFX, SDMA, power, display, UVD, and VCE blocks in the required order.

## Dependencies
The file depends on AMDGPU core headers, ATOM BIOS helpers, IH/UVD/VCE/GMC/GFX/SDMA/DCE/SMU IP block headers, KFD and VKMS integration, register definition headers for CIK-era BIF, DCE, GCA, GMC, OSS, SMU, and Linux firmware, PCI, module, and DRM APIs. `cikd.h` supplies local packet/register constants and `cik.h` publishes the small common interface.

## Integration points
This is the entry point that maps CIK ASIC types such as Bonaire, Hawaii, Kaveri, Kabini, and Mullins into the AMDGPU IP block framework. Its ASIC callbacks are used by device initialization, reset recovery, debug register reads, BIOS loading, HDP cache flush/invalidate operations, PCIe counters, video clock changes, and video capability queries. Display integration chooses virtual display, DC, or legacy DCE IP blocks depending on build/runtime support.

## Risks
Chip-specific switch coverage is strict; unsupported ASIC types return `-EINVAL`. Golden register and ASPM programming are hardware-sensitive and can affect stability if applied to the wrong revision. Reset paths differ between APUs and dGPUs and interact with PCI bus mastering, firmware scratch flags, and BACO support. `cik_need_full_reset` always returns true, so recovery policy is conservative. PCIe Gen3 equalization and ASPM programming depend on platform capabilities and may silently return early.

## Test/build signals
Build validation covers all referenced IP block symbols and register macros for enabled configuration options such as DC. Runtime signals include logs for PCIe speed enablement, BACO or PCI config reset selection, reset soft-register dumps from lower blocks, timeout returns from UVD/VCE clock programming, and successful device initialization across each supported ASIC type. Video capability queries return `-EINVAL` for unsupported chips.
