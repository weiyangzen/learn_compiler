# Research: sources/linux/drivers/platform/x86/intel/pmc/icl.c

## Purpose
`icl.c` defines Ice Lake PMC platform data. It extends Cannon Lake PPFEAR coverage with Ice Lake-specific entries and exposes `icl_pmc_dev` for CPU matching in the common PMC core driver.

## Important APIs/Data Structures
- `icl_pfear_map` adds the extra Ice Lake PPFEAR bucket entries such as `TAM`, `GBETSN`, and `TBTLSX`.
- `ext_icl_pfear_map` chains the shared `cnp_pfear_map` with the Ice Lake extension.
- `icl_reg_map` describes Ice Lake offsets and limits, reusing Cannon Lake SLP_S0 debug and LTR maps while changing the SLP_S0 counter step, PPFEAR bucket count, and LTR ignore maximum.
- `icl_pmc_dev` is the platform descriptor consumed by `core.c`.

## Control Flow
There is no custom init callback. `core.c` selects `icl_pmc_dev`, then `generic_core_init()` maps the primary PMC using the legacy LPIT/default base method and the `icl_reg_map`. Debugfs files are created according to the map capabilities.

## Dependencies
The file depends on `core.h` for Cannon Lake shared maps, register offsets, common `msr_map`, and `struct pmc_dev_info`. It has no direct Linux subsystem includes beyond the header.

## Integration Points
`core.c` maps `INTEL_ICELAKE_L`, `INTEL_ICELAKE_NNPI`, and Tremont-L style entries to `icl_pmc_dev`. The shared `cnp_slps0_dbg_maps` and `cnp_ltr_show_map` mean Ice Lake debugfs output is aligned with Cannon Lake naming while adding Ice Lake PPFEAR rows.

## Risks
The file relies on reused Cannon Lake maps remaining valid for Ice Lake. A wrong `ppfear_buckets` value would either omit Ice Lake entries or cause debugfs to read unmapped/unintended bytes. Since there is no custom suspend callback, Ice Lake does not get the Cannon Lake C1 auto-demotion and GBE LTR quirk unless another path assigns it.

## Test/Build Signals
Compile coverage requires the PMC core driver and Ice Lake CPU ID declarations. Runtime validation is successful probe on Ice Lake hardware and sensible debugfs output for `pch_ip_power_gating_status`, `slp_s0_debug_status`, and `ltr_show`.
