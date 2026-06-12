# Research: sources/linux/drivers/platform/x86/intel/pmc/cnp.c

## Purpose
`cnp.c` provides Cannon Lake Point platform definitions for the PMC core driver. It supplies shared Cannon Lake style PPFEAR, SLP_S0 debug, and LTR maps used by Cannon Lake and several later platforms, plus suspend/resume quirks needed for suspend-to-idle package C-state behavior.

## Important APIs/Data Structures
- `cnp_pfear_map`, `cnp_slps0_dbg*_map`, and `cnp_ltr_show_map` label platform power-gating, SLP_S0 debug, and latency tolerance registers.
- `cnp_reg_map` describes the Cannon Lake MMIO map: SLP_S0 counter offset, SLP_S0 debug offset, PPFEAR offset/count, PM_CFG read-disable bit, LTR ignore offset, and ETR3.
- `cnl_suspend()` and `cnl_resume()` are exported platform callbacks reused by Cannon Lake and newer SoCs.
- Per-CPU `pkg_cst_config` saves `MSR_PKG_CST_CONFIG_CONTROL` while C1 auto-demotion is disabled.

## Control Flow
Probe does not enter this file directly; `core.c` selects `cnp_pmc_dev` from its CPU table, then `generic_core_init()` consumes `cnp_reg_map`. During suspend, `cnl_suspend()` calls `s2idle_cpu_quirk(disable_c1_auto_demote)` unless firmware suspend is used. It also tells the PMC to ignore GBE LTR index 3 to avoid a cable-attached GBE LTR blocking PC10. During resume, `cnl_resume()` restores C1 auto-demotion across online CPUs, restores the GBE LTR, and calls `pmc_core_resume_common()` for S0ix diagnostics.

## Dependencies
The file depends on `core.h` for register constants and PMC helper declarations, `<asm/msr.h>` for package C-state MSR access, SMP helpers for per-CPU callbacks, and suspend helpers to distinguish firmware suspend from suspend-to-idle.

## Integration Points
`cnp_reg_map` is referenced by `core.h` and by other platform files. `cnl_suspend()` and `cnl_resume()` are reused by Tiger Lake, Meteor Lake, Arrow Lake, Lunar Lake, Panther Lake, and Wildcat Lake platform descriptors. `spt.c` may choose `cnp_pmc_dev` when a Kaby Lake CPU is paired with a Cannon Lake PCH.

## Risks
The C1 auto-demotion quirk writes a per-core MSR on all online CPUs, so suspend/resume ordering and CPU hotplug assumptions matter. The GBE LTR index is hard-coded as `3`; if an LTR table changes while reusing these callbacks, it could ignore the wrong agent. The shared `cnp_ltr_show_map` includes entries for later platforms, so `ltr_ignore_max` must keep invalid ignore indices from being writable.

## Test/Build Signals
Build signals are successful compilation of the PMC core module with Cannon Lake support. Runtime signals include debugfs `slp_s0_debug_status`, `ltr_show`, `ltr_ignore`, and suspend/resume logs when `warn_on_s0ix_failures` is enabled. No KUnit test directly covers this file.
