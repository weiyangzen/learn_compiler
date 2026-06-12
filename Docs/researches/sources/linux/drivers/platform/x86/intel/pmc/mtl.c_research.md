# Research: sources/linux/drivers/platform/x86/intel/pmc/mtl.c

## Purpose
`mtl.c` defines Meteor Lake PMC platform data and establishes the multi-PMC SSRAM/PMT pattern used by later platforms. It covers SoC-M, IOE-P, and IOE-M PMC register maps, telemetry GUIDs, LTR/PPFEAR/LPM bit names, DMU telemetry GUIDs, and D3hot fixups for unbound GNA/IPU/VPU devices.

## Important APIs/Data Structures
- `MTL_LPM_REG_INDEX` identifies PMT LPM requirement samples.
- `mtl_socm_reg_map`, `mtl_ioep_reg_map`, and `mtl_ioem_reg_map` describe per-die MMIO sizes, PPFEAR buckets, LPM status maps, residency offsets, LTR maps, and telemetry GUIDs.
- `mtl_pmc_info_list` maps SSRAM device IDs to those register maps.
- Exported bit maps such as `mtl_socm_pfear_map`, `mtl_socm_d3_status_*`, `mtl_socm_vnn_req_status_*`, `mtl_socm_vnn_misc_status_map`, `mtl_socm_signal_status_map`, `mtl_socm_reg_map`, and `mtl_ioep_reg_map` are reused by Arrow Lake and newer files.
- `mtl_pmc_dev` is the CPU-match platform descriptor.

## Control Flow
Probe enters through `mtl_core_init()`, which calls `mtl_d3_fixup()` and then `generic_core_init()`. Generic init uses SSRAM telemetry to add the main, IOE, and PCH PMC slots if present. For each discovered PMC it selects a register map by device ID, maps MMIO, determines enabled low power modes, and reads PMT LPM requirements from telemetry endpoints. Resume runs `mtl_d3_fixup()` again before `cnl_resume()`.

## Dependencies
The file depends on PCI helpers for device power-state fixups and on `core.h` for common structures, constants, and helper declarations. It integrates with SSRAM telemetry through device IDs and with PMT telemetry through LPM and DMU GUIDs.

## Integration Points
`core.c` selects `mtl_pmc_dev` for Meteor Lake. `ssram_telemetry.c` must discover `PMC_DEVID_MTL_SOCM`, `PMC_DEVID_MTL_IOEP`, or `PMC_DEVID_MTL_IOEM`. PMT telemetry provides both low-power requirement tables and die C6 residency via `MTL_PMT_DMU_GUIDS`. Later platform files reuse many MTL maps and offsets.

## Risks
This file has large declarative tables; misordered arrays can cause `pmc_core_lpm_display()` and requirement decoding to correlate names with the wrong register. `mtl_ioem_reg_map` is similar to IOE-P but not identical, so copy/paste drift is a risk. If SSRAM discovery fails, `generic_core_init()` falls back to the primary map, which reduces multi-PMC coverage.

## Test/Build Signals
Build signals include successful compilation of the PMC core with MTL objects and PMT telemetry symbols. Runtime validation includes seeing multiple PMC sections in `ltr_show`, `pch_ip_power_gating_status`, and substate debugfs files, successful PMT endpoint registration, and `die_c6_us_show` when DMU telemetry is found.
