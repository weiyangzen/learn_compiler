# Research: sources/linux/drivers/platform/x86/intel/pmc/wcl.c

## Purpose
`wcl.c` defines Wildcat Lake PMC platform data. It builds on Panther Lake style PCD support with WCL-specific PPFEAR, LTR, LPM, D3, VNN, blocker, and register-map definitions, plus an NPU D3hot fixup.

## Important APIs/Data Structures
- `wcl_pcdn_pfear_map` and `wcl_pcdn_ltr_show_map` label WCL PCD-N power-gating and LTR registers.
- `wcl_pcdn_*_map` arrays define WCL-specific power-gating, D3, VNN request, misc, and resource blocker labels.
- `wcl_pcdn_lpm_maps` reuses PTL clocksource, VNN3, and signal maps while using WCL-specific maps for other registers.
- `wcl_pcdn_blk_maps` orders the blocker maps used by the S0ix blocker requirement path.
- `wcl_pcdn_reg_map` sets WCL MMIO length, blocker count/offset, PTL-style LPM count, and `PCDN_LPM_REQ_GUID`.
- `wcl_pmc_info_list` maps `PMC_DEVID_WCL_PCDN` to the WCL map.
- `wcl_pmc_dev` is the platform descriptor.

## Control Flow
`wcl_core_init()` sets the WCL NPU PCI device to D3hot when unbound, then calls `generic_core_init()`. Generic init uses SSRAM telemetry, maps the discovered PCD-N PMC, determines LPM modes, and reads blocker requirements with `pmc_core_pmt_get_blk_sub_req()`. Resume repeats the D3 fixup and delegates to `cnl_resume()`.

## Dependencies
The file depends on PCI helpers, `core.h`, SSRAM telemetry through device IDs, and PMT telemetry through the blocker requirement GUID. It reuses exported PTL maps, making PTL and WCL platform files linked at build time.

## Integration Points
`core.c` selects `wcl_pmc_dev` for Wildcat Lake. `ssram_telemetry.c` must recognize `PMC_DEVID_WCL_PCDN`. Debugfs integration uses `pmc_core_substate_blk_req_fops`, not the register-index requirement view.

## Risks
WCL reuses PTL maps for some status groups; if WCL hardware diverges, debugfs labels can become wrong. `num_s0ix_blocker` and `blocker_req_offset` must match PMT telemetry exactly. The NPU D3hot fixup uses a hard-coded PCI device ID and should remain limited to unbound devices.

## Test/Build Signals
Build signals include compiling WCL support with PTL exported maps visible. Runtime validation includes SSRAM discovery, WCL debugfs map output, blocker requirement display, and suspend/resume with D3hot fixup.
