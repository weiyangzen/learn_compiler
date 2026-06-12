# Research: sources/linux/drivers/powercap/intel_rapl_msr.c

## Purpose
This file implements the RAPL backend that accesses package, core, graphics, DRAM, and platform RAPL registers through x86 MSRs. It creates a platform device on supported CPUs and supplies the common RAPL layer with MSR register maps, primitive bit layouts, platform defaults, CPU hotplug callbacks, and optional MSR-based RAPL PMU support.

## Important APIs/Data Structures
Important objects are `rapl_msr_priv_intel`, `rapl_msr_priv_amd`, `rpi_msr[]`, the `rapl_defaults_*` platform tables, and `rapl_ids[]`. Backend callbacks are `rapl_msr_read_raw()` and `rapl_msr_write_raw()`. Platform driver entry points are `rapl_msr_probe()` and `rapl_msr_remove()`, with CPU hotplug handlers `rapl_cpu_online()` and `rapl_cpu_down_prep()`.

## Control Flow
`intel_rapl_msr_init()` registers the platform driver, matches the boot CPU against `rapl_ids[]`, and creates `intel_rapl_msr` platform data with the matched defaults. Probe selects Intel or AMD/Hygon register maps, installs MSR callbacks, attaches defaults and primitive metadata, enables PL4 or PMU support when the defaults request it, registers the `intel-rapl` powercap control type, and installs a dynamic CPU hotplug state. CPU online creates or updates a RAPL package; CPU down removes the package when its last CPU disappears.

## Dependencies
The file depends on x86 CPU family matching, `rdmsrq_safe_on_cpu()`, `smp_call_function_single()`, IOSF MBI access for Atom floor-frequency control, the common RAPL namespace, and powercap registration. AMD/Hygon support is monitor-only because the AMD private map only supplies energy status registers.

## Integration Points
It integrates with the common RAPL package logic through `rapl_add_package_cpuslocked()`, `rapl_find_package_domain_cpuslocked()`, and package PMU helpers. It integrates with Linux CPU hotplug using `cpuhp_setup_state()`, and with module loading through a generated platform device rather than direct CPU driver probing.

## Risks
MSR layouts are CPU-specific; wrong defaults can expose invalid bits or fail reads. PMU-context reads intentionally bypass cross-CPU IPI overhead and assume package MSRs are readable from the executing CPU. PL4 support repurposes `MSR_VR_CURRENT_CONFIG`, so enabling it on the wrong model would be hazardous. Atom floor-frequency writes rely on sideband registers and cached original state.

## Test/Build Signals
Build signals include successful module compilation with `MODULE_IMPORT_NS("INTEL_RAPL")`. Runtime success is visible through creation of `/sys/class/powercap/intel-rapl:*`, messages such as `PL4 support detected`, and CPU hotplug maintaining zones across online/offline operations.
