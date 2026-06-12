# Research: sources/linux/drivers/platform/x86/intel/pmc/ptl.c

## Purpose
`ptl.c` defines Panther Lake PMC platform data. It describes the PCD-P/PCD-H register layout, LTR and PPFEAR labels, low-power status maps, S0ix blocker maps, SSRAM device matching, PMT blocker requirement decoding, and D3hot fixups for IPU/NPU devices.

## Important APIs/Data Structures
- `ptl_pcdp_pfear_map`, `ptl_pcdp_ltr_show_map`, and many `ptl_pcdp_*_map` arrays label platform status bits.
- Exported maps `ptl_pcdp_clocksource_status_map`, `ptl_pcdp_vnn_req_status_3_map`, and `ptl_pcdp_signal_status_map` are reused by Wildcat Lake.
- `ptl_pcdp_blk_maps` orders blocker maps for S0ix blocker requirement display.
- `ptl_pcdp_reg_map` contains `PTL_PCD_PMC_MMIO_REG_LEN`, `PTL_LPM_NUM_MAPS`, `PTL_NUM_S0IX_BLOCKER`, `PTL_BLK_REQ_OFFSET`, and the `PCDP_LPM_REQ_GUID`.
- `ptl_pmc_info_list` maps both `PMC_DEVID_PTL_PCDH` and `PMC_DEVID_PTL_PCDP` to the same map.
- `ptl_pmc_dev` is the platform descriptor.

## Control Flow
`ptl_core_init()` performs the IPU/NPU D3hot fixup and calls `generic_core_init()`. Because `ptl_pmc_dev` provides a `regmap_list`, generic init uses SSRAM telemetry to obtain the PCD PMC base and device ID. The platform uses `pmc_core_pmt_get_blk_sub_req()` rather than the register-index LPM requirement reader, so PMT samples are read as a flat blocker requirement table starting at `PTL_BLK_REQ_OFFSET`. Resume repeats D3 fixups before `cnl_resume()`.

## Dependencies
The file depends on PCI helpers and `core.h`. It reuses Cannon/Tiger/Meteor/Lunar register constants and common suspend/resume helpers. It relies on SSRAM telemetry for base discovery and PMT telemetry for blocker requirement data.

## Integration Points
`core.c` selects `ptl_pmc_dev` for Panther Lake. `ssram_telemetry.c` must discover PTL PCD device IDs. Debugfs integration differs from MTL/ARL/LNL by using `pmc_core_substate_blk_req_fops` for `substate_requirements`.

## Risks
The S0ix blocker path depends on the `blk` field and the declared blocker count matching telemetry layout. `ptl_pcdp_reg_map` uses `LNL_PPFEAR_NUM_ENTRIES` and LNL-style blocker offsets while adding PTL-specific counts, so cross-generation assumptions need review when hardware revisions change. Shared exported maps used by WCL make renames or bit changes externally visible.

## Test/Build Signals
Build signals include compiling the PMC core with Panther Lake CPU IDs and SSRAM telemetry support. Runtime signals include successful PCD SSRAM discovery, debugfs `s0ix_blocker`, `substate_requirements` using blocker requirements, and suspend/resume behavior with IPU/NPU D3hot fixups.
