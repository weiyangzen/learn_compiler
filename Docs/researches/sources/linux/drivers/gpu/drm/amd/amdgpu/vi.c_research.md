# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c

## Purpose

This file is the common AMDGPU support layer for VI-family ASICs such as Topaz, Tonga, Fiji, Polaris, Carrizo, Stoney, and VegaM. It wires ASIC function callbacks, indirect register accessors, golden-register programming, reset behavior, clock setup, video codec reporting, power/clock gating, doorbell aperture control, and per-chip IP-block registration into the broader AMDGPU device initialization flow.

## Important APIs/Data Structures

- `vi_asic_funcs` is the main ASIC callback table. It supplies BIOS reads, register reads, reset, reset-method selection, xclk lookup, UVD/VCE clock programming, HDP flush/invalidate, PCIe counters, BACO support, doorbell-index initialization, and video codec query callbacks.
- `vi_common_ip_funcs` and `vi_common_ip_block` define the common IP block lifecycle: early init, late init, software init, hardware init/fini, suspend/resume, clockgating, and powergating hooks.
- `vi_set_ip_blocks()` is the exported chip dispatch function that adds the correct GMC, IH, GFX, SDMA, display, UVD, VCE, SMU, ACP, and virtual-display IP blocks for each VI ASIC.
- The static codec tables (`topaz_*`, `tonga_*`, `polaris_*`, `cz_*`) describe UVD/VCE encode and decode capabilities returned through `vi_query_video_codecs()`.
- The indirect register helpers (`vi_pcie_*`, `vi_smc_*`, `cz_smc_*`, `vi_uvd_ctx_*`, `vi_didt_*`, `vi_gc_cac_*`) install locked accessor functions into `adev->reg`.
- `vi_allowed_read_registers` and `vi_get_register_value()` constrain and normalize user-visible register reads, including cached values for tiling, backend, and raster configuration registers.

## Control Flow

- Early device setup enters `vi_common_early_init()`. It chooses APU versus discrete SMC accessors, installs all VI register accessor callbacks, assigns `adev->asic_funcs`, reads revision IDs, sets clockgating/powergating flags per `adev->asic_type`, and initializes SR-IOV mailbox support when running as a VF.
- Hardware bring-up enters `vi_common_hw_init()`. It programs chip-specific golden registers through `vi_init_golden_registers()`, configures ASPM through `vi_program_aspm()`, and enables the legacy doorbell aperture for discrete GPUs.
- Hardware shutdown and suspend enter `vi_common_hw_fini()` or `vi_common_suspend()`, which disable the doorbell aperture and release SR-IOV mailbox IRQ state when applicable. Resume reruns the hardware init path.
- Reset selection flows through `vi_asic_reset_method()`: explicit legacy/BACO module choices are honored, unsupported explicit choices fall back to auto, and auto selects BACO for supported discrete ASICs or legacy PCI config reset otherwise. `vi_asic_reset()` skips APUs, then runs BACO or `vi_asic_pci_config_reset()`.
- Clock programming uses AtomBIOS dividers in `vi_set_uvd_clock()`, `vi_set_uvd_clocks()`, and `vi_set_vce_clocks()`, with different register paths for APUs and discrete GPUs.
- Clockgating requests use direct register updates for selected ASICs and SMU messages for Tonga/Polaris/VegaM families. `vi_common_get_clockgating_state()` reads back BIF, HDP, and ROM state bits.
- `vi_set_ip_blocks()` is called after ASIC identification and constructs the ordered IP block list. It varies memory-controller versions, interrupt handlers, display path, media engines, SDMA generation, and optional ACP/DC/VKMS blocks by ASIC and virtualization state.

## Dependencies

- Core AMDGPU device structures and helpers from `amdgpu.h`, `amdgpu_atombios.h`, `amdgpu_ih.h`, `amdgpu_uvd.h`, `amdgpu_vce.h`, `amdgpu_ucode.h`, `amd_pcie.h`, and `atom.h`.
- Register definitions from VI-era GMC, OSS, BIF, GFX, SMU, UVD, VCE, and DCE generated headers.
- IP block declarations from sibling files for GMC, GFX, SDMA, IH, DCE/DC, UVD, VCE, ACP, VKMS, and SR-IOV support.
- Kernel PCI, delay, lock, and device APIs are used for PCI config reset, ASPM programming, register locking, and timed polling.

## Integration Points

- Exported functions in `vi.h` are consumed by AMDGPU family dispatch code: `vi_srbm_select()`, `vi_set_virt_ops()`, `vi_set_ip_blocks()`, and `legacy_doorbell_index_init()`.
- `adev->asic_funcs` lets generic AMDGPU code call VI-specific reset, BIOS, clock, HDP, PCIe, and video-capability behavior without chip-family conditionals.
- `adev->reg.*` accessor assignments allow other IP blocks to use common `RREG32_*`/`WREG32_*` paths for PCIE, SMC, UVD context, DIDT, and GC CAC indirect spaces.
- SR-IOV hooks integrate with `mxgpu_vi` mailbox setup and virtual display handling.
- Display integration chooses VKMS, DC/DM, or legacy DCE blocks depending on build configuration and runtime capability.

## Risks

- The file contains many chip-specific branches. A wrong `asic_type`, revision adjustment, or flag combination can enable unsupported clockgating, powergating, reset, or media blocks.
- Indirect register access relies on correct spinlock use and index/data register pairing. Missing locks or stale index writes can corrupt unrelated register accesses.
- ASPM and clock setup touch PCIe and SMC state directly, so small bitfield mistakes can cause link instability, hangs, or power-management regressions.
- Register reads are intentionally whitelisted. Adding a register without considering indexed access or cached values could expose unsafe hardware state or return misleading data.
- Reset behavior differs between APUs, BACO-capable discrete GPUs, and legacy reset paths; assuming one reset mechanism across all VI chips is unsafe.

## Test/Build Signals

- Build signal: this file must compile with the selected AMDGPU configuration and all referenced IP block symbols available for the enabled options (`CONFIG_DRM_AMD_DC`, `CONFIG_DRM_AMD_ACP`, SR-IOV support).
- Initialization signal: supported VI ASICs should complete `vi_common_early_init()` and `vi_set_ip_blocks()` without `-EINVAL`, and the ordered IP block list should match the detected chip.
- Runtime signal: suspend/resume, BACO or PCI config reset, UVD/VCE clock changes, HDP flush/invalidate, and video codec capability queries exercise the major callback paths.
- Debug signal: allowed register reads should succeed only for entries in `vi_allowed_read_registers`, while unsupported offsets return `-EINVAL`.
