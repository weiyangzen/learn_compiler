# Research: sources/linux/drivers/platform/x86/intel/pmc/core.c

## Purpose
`core.c` is the main Intel PMC Core platform driver. It discovers the PMC for supported Intel client SoCs, maps PMC MMIO registers, exposes debugfs/sysfs diagnostics, reads PMT telemetry for low-power requirements and die C6 residency, applies suspend/resume power quirks, and reports S0ix residency to the kernel power-management core.

## Important APIs/Data Structures
- `pmc_lpm_modes` names S0i2/S0i3 low power substates.
- `msr_map` lists package C-state residency MSRs.
- `pmc_core_reg_read()` and `pmc_core_reg_write()` wrap MMIO access through `struct pmc`.
- Debugfs show/write handlers implement `slp_s0_residency_usec`, `ltr_show`, `ltr_ignore`, `ltr_restore`, `pch_ip_power_gating_status`, `substate_*`, `s0ix_blocker`, `package_cstate_show`, and optional PMT-derived files.
- `generic_core_init()` initializes either SSRAM-discovered multi-PMC devices or a legacy primary PMC.
- `pmc_core_pmt_get_lpm_req()` and `pmc_core_pmt_get_blk_sub_req()` decode PMT telemetry requirement tables.
- `pmc_core_probe()`, `pmc_core_remove()`, `pmc_core_suspend()`, and `pmc_core_resume()` implement the platform driver lifecycle.

## Control Flow
Probe allocates `struct pmc_dev`, matches the CPU against `intel_pmc_core_ids[]`, allocates the primary `struct pmc`, prepares package C-state storage, initializes the mutex, and invokes the platform-specific `.init` callback or `generic_core_init()`. Generic init tries SSRAM when a platform provides `regmap_list`; if SSRAM is not ready it returns probe defer, and if it fails otherwise it falls back to LPIT/default primary mapping. It then discovers enabled LPM modes, optionally registers PUNIT PMT telemetry, and reads PMT requirement data for SSRAM platforms.

After init, probe checks PMC read-disable state, applies DMI quirks, registers debugfs files according to map capabilities, reports maximum hardware sleep, and marks the singleton device initialized. Suspend optionally calls a platform callback, ignores all LTRs, saves PKGC and S0ix counters for suspend-to-idle, and resume restores LTRs, calls the platform resume callback, and runs common S0ix failure diagnostics.

## Dependencies
The file depends on Linux platform, ACPI, PCI, debugfs, suspend, DMI, MSR, CPUID, TSC, PMT telemetry, and SSRAM telemetry APIs. It consumes the platform descriptors exported by `spt.c`, `cnp.c`, `icl.c`, `tgl.c`, `mtl.c`, `arl.c`, `lnl.c`, `ptl.c`, and `wcl.c`.

## Integration Points
The driver binds to ACPI HID `INT33A1` or platform devices created by `pltdrv.c`. It imports `INTEL_PMT_TELEMETRY` and calls PMT endpoint helpers. It consumes `pmc_ssram_telemetry_get_pmc_info()` from `ssram_telemetry.c` to support multi-PMC platforms. Userspace sees sysfs `etr3` and debugfs `pmc_core/*`.

## Risks
This code has hardware-facing risks: incorrect register maps can misread or write PMC control bits, LTR ignore writes affect suspend behavior, and ETR3 writes can alter CF9 reset behavior. SSRAM and PMT init order is asynchronous, so `-EPROBE_DEFER` handling is important. `pmc_core_resume_common()` uses the primary PMC map when displaying LPM status across PMCs, which depends on map compatibility. Debugfs output correctness relies on terminator entries in bit-map arrays.

## Test/Build Signals
Primary build signal is compiling the `intel_pmc_core` driver and all selected platform objects. Runtime validation includes successful probe logs, populated debugfs files, valid S0ix residency deltas after suspend-to-idle, PMT requirement files on supported platforms, and no MMIO mapping failures. PMT KUnit tests validate adjacent PMT discovery behavior but not this file directly.
