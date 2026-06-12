# Research: sources/linux/drivers/platform/x86/intel/pmc/arl.c

## Purpose
`arl.c` supplies Arrow Lake platform data for the Intel PMC core driver. It defines register maps and bit-name tables for Arrow Lake SoC-S, PCH-S, IOE-P, and SoC-M style PMC devices, then exposes `arl_pmc_dev` and `arl_h_pmc_dev` so `core.c` can bind the generic PMC implementation to the correct per-die MMIO layout and telemetry GUIDs.

## Important APIs/Data Structures
- `struct pmc_bit_map` tables describe LTR, PPFEAR, low power mode status, D3 status, VNN request, misc, and signal bits.
- `arl_socs_reg_map` and `arl_pchs_reg_map` are `struct pmc_reg_map` instances with offsets, lengths, map arrays, SLP_S0 tick information, LPM telemetry indices, and telemetry GUIDs.
- `arl_pmc_info_list` maps SSRAM-discovered device IDs (`PMC_DEVID_ARL_IOEP`, `PMC_DEVID_ARL_SOCS`, `PMC_DEVID_ARL_PCHS`, `PMC_DEVID_ARL_SOCM`) to register maps.
- `arl_pmc_dev` and `arl_h_pmc_dev` are the integration objects consumed by `intel_pmc_core_ids[]` in `core.c`.

## Control Flow
The file is mostly declarative. During probe, `core.c` selects either `arl_pmc_dev` or `arl_h_pmc_dev` based on CPU model. Their `init` callbacks run `arl_core_init()` or `arl_h_core_init()`, which first put selected NPU/GNA PCI devices into D3hot via `pmc_core_set_device_d3()` and then call `generic_core_init()`. Generic init uses `arl_pmc_info_list` with SSRAM telemetry to instantiate available PMCs, reads enabled LPM modes, registers DMU telemetry if GUIDs are available, and reads LPM requirement registers through `pmc_core_pmt_get_lpm_req()`.

Suspend and resume reuse Cannon Lake behavior through `cnl_suspend()` and `cnl_resume()`. The ARL resume wrappers repeat the D3 fixup before delegating to the common resume path, preserving the package C-state workaround after resume.

## Dependencies
This file depends on `core.h` for offsets, IDs, shared maps, and declarations for helper functions. It reuses Meteor Lake maps such as `mtl_ioep_reg_map`, `mtl_socm_reg_map`, `mtl_socm_*` bit maps, plus generic `msr_map`. It uses PCI helpers only for the D3 fixup path.

## Integration Points
`core.c` references `arl_pmc_dev` for `INTEL_ARROWLAKE` and `arl_h_pmc_dev` for Arrow Lake H/U. SSRAM discovery in `ssram_telemetry.c` must expose the ARL device IDs or `generic_core_init()` falls back to legacy primary-PMC mapping. PMT telemetry is used through the `.pci_func`, `.dmu_guids`, `.sub_req_show`, and `.sub_req` fields.

## Risks
The file is sensitive to hardware documentation accuracy: an incorrect bit name, offset, LTR ignore maximum, or GUID can silently mislabel debugfs output or break requirement decoding. `arl_pchs_reg_map` uses `ext_arl_socs_pfear_map`, which may be intentional sharing but is a review point because PCH-S has its own LPM tables. D3 fixups affect devices without bound drivers; incorrect PCI IDs could change power state for an unintended device.

## Test/Build Signals
Build coverage comes from compiling the Intel PMC core driver for x86 with Arrow Lake CPU ID support. Runtime validation is through successful PMC probe, `/sys` `etr3`, debugfs `pmc_core` files, SSRAM discovery of ARL PMCs, and suspend/resume diagnostics. No local unit test exists in this file.
