# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c

## Purpose
`soc15.c` implements the common AMDGPU ASIC and IP-block glue for SOC15-era GPUs, including Vega, Raven, Renoir, Arcturus, Aldebaran, and related GC 9.x variants. It wires device-level ASIC callbacks, register access helpers, reset policy, video codec capability reporting, doorbell setup, clock/power gating hooks, and the `vega10_common_ip_block` lifecycle.

## Important APIs/Data Structures
The central exported block is `vega10_common_ip_block`, which points at `soc15_common_ip_funcs`. The file also defines three `amdgpu_asic_funcs` tables: `soc15_asic_funcs`, `vega20_asic_funcs`, and `aqua_vanjaram_asic_funcs`, selected by GC IP version. Important helpers include `soc15_grbm_select()`, `soc15_program_register_sequence()`, `soc15_set_virt_ops()`, `soc15_query_video_codecs()`, `soc15_asic_reset_method()`, and `soc15_common_*()` lifecycle callbacks.

## Control Flow
Initialization enters through `soc15_common_early_init()`. It installs indirect PCIe/register accessors, sets UVD/DIDT/CAC register callbacks, reads revision IDs, then switches on `amdgpu_ip_version(adev, GC_HWIP, 0)` to choose ASIC functions, external revision IDs, clock-gating flags, and power-gating flags. Later stages enable SR-IOV mailbox IRQs, DF software init, ASPM, NBIO registers, HDP remapping, and doorbell apertures. Reset flow uses `soc15_asic_reset_method()` to choose PCI, BACO, Mode1, Mode2, or link reset and dispatches through `soc15_asic_reset()`.

## Dependencies
The file depends on AMDGPU core structures, NBIO, HDP, DF, SMUIO, GMC, PSP, DPM, RAS, XGMI, SR-IOV mailbox support, and many generated register offset/mask headers. Its register access assumes `adev->reg_offset` has been initialized by the correct per-ASIC `*_reg_base_init()` function.

## Integration Points
Other IP blocks consume `soc15_grbm_select()` and SOC15 register macros. Device setup consumes `vega10_common_ip_block`. Debug/register read paths use `soc15_read_register()` and its allowlist. Runtime power management, reset recovery, SR-IOV, RAS, and video capability queries all enter through the installed `adev->asic_funcs`.

## Risks
The early-init switch is dense and hardware-specific; missing a GC IP version returns `-EINVAL` and prevents device bring-up. Reset selection depends on firmware versions, RAS state, XGMI CPU connectivity, and module parameters, so regressions can affect recovery paths. Several functions are explicit stubs (`soc15_read_disabled_bios()`, UVD/VCE clock programming, powergating), which may hide unsupported behavior behind success returns. Register allowlists must remain conservative because they expose direct register reads.

## Test/Build Signals
Compile coverage should confirm every selected IP version has matching register headers and function tables. Runtime signals include successful `soc15_common_early_init()`, doorbell aperture setup, video codec query results, suspend/resume reset behavior, SR-IOV mailbox IRQ acquisition, and `get_clockgating_state()` output. No focused unit tests are present in this file.
