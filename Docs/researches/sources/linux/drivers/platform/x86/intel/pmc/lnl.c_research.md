# Research: sources/linux/drivers/platform/x86/intel/pmc/lnl.c

## Purpose
`lnl.c` defines Lunar Lake PMC platform data for the common PMC core. It supplies the SoC-M register map, LTR and PPFEAR names, low power mode status maps, S0ix blocker maps, SSRAM device matching, and D3hot fixups for devices that can otherwise block package C-state entry.

## Important APIs/Data Structures
- `LNL_LPM_REG_INDEX` identifies PMT LPM requirement registers used with `pmc_core_pmt_get_lpm_req()`.
- `lnl_*_map` arrays label LTRs, PPFEAR bits, LPM status registers, D3 status, VNN requirements, misc requirements, signal status, and blocker resources.
- `lnl_blk_maps` is distinct from `lnl_lpm_maps`; it uses the `blk` field in `struct pmc_bit_map` to step through S0ix blocker counters.
- `lnl_socm_reg_map` sets register offsets, `LNL_PMC_MMIO_REG_LEN`, `LNL_PPFEAR_NUM_ENTRIES`, LPM metadata, blocker metadata, and the telemetry GUID.
- `lnl_pmc_info_list` maps `PMC_DEVID_LNL_SOCM` to the LNL register map.
- `lnl_pmc_dev` provides the platform descriptor.

## Control Flow
`core.c` selects `lnl_pmc_dev` for Lunar Lake. `lnl_core_init()` first calls `lnl_d3_fixup()` to set IPU and NPU devices to D3hot when unbound, then delegates to `generic_core_init()`. Generic init uses SSRAM telemetry to find the PMC base and device ID, maps the LNL register space, discovers enabled LPM modes, and reads PMT LPM requirement registers. Resume repeats the D3 fixup and then uses `cnl_resume()`.

## Dependencies
The file depends on PCI helpers for D3 fixups and `core.h` for constants, helper declarations, and shared callbacks. It reuses Cannon Lake style LTR offsets and Meteor/Tiger Lake style LPM offset constants through the header.

## Integration Points
`ssram_telemetry.c` must expose `PMC_DEVID_LNL_SOCM` before the core can use SSRAM init. PMT telemetry is selected by `.pci_func = 2`, `.sub_req_show = pmc_core_substate_req_regs_fops`, and `.sub_req = pmc_core_pmt_get_lpm_req`. Debugfs uses `s0ix_blocker_maps` for blocker counter display in addition to normal LPM status files.

## Risks
Many map entries include nonzero `blk` values that drive blocker counter offset advancement; incorrect values can desynchronize `s0ix_blocker` output. The file uses extensive hardware-specific names and reserved entries, so documentation drift can mislead diagnostics. D3hot fixups rely on hard-coded PCI IDs and only affect devices without active drivers.

## Test/Build Signals
Build coverage comes from compiling the PMC core with Lunar Lake CPU IDs and SSRAM telemetry support. Runtime signals include SSRAM discovery, debugfs `s0ix_blocker`, `substate_requirements`, `substate_status_registers`, and successful suspend/resume with D3 fixup logs if applicable.
