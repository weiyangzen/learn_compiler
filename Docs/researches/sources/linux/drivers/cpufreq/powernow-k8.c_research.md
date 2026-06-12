# Research: sources/linux/drivers/cpufreq/powernow-k8.c

## Purpose
- Implements frequency and voltage transitions for AMD K8-era processors using FID/VID MSRs, with ACPI `_PSS` as the preferred firmware source and legacy PSB/PST fallback.
- Shares per-core policy state across sibling CPUs and serializes transitions carefully.

## Important APIs/Data Structures
- `struct powernow_k8_data` from `powernow-k8.h`: stores transition parameters, current FID/VID, ACPI state, and the cpufreq table.
- `fidvid_mutex` plus per-CPU `powernow_data`.
- Transition helpers `core_voltage_pre_transition()`, `core_frequency_transition()`, `core_voltage_post_transition()`, and `transition_fid_vid()`.
- Discovery helpers `powernow_k8_cpu_init_acpi()`, `find_psb_table()`, and `fill_powernow_table()`.

## Control Flow
- `powernowk8_init()` rejects unsupported CPUs, bails out in favor of `acpi-cpufreq` on newer `HW_PSTATE` systems, and registers the driver when all online CPUs qualify.
- `powernowk8_cpu_init()` allocates per-policy state, tries ACPI `_PSS` discovery first, falls back to legacy PSB/PST only for UP/CPU0 situations, computes transition latency, initializes FID/VID control MSRs on the target CPU, and shares the resulting state across the policy's core siblings.
- Runtime transitions flow through `powernowk8_target()` and `work_on_cpu()`, which re-read current values, lock `fidvid_mutex`, decode the requested table entry, and run the three-phase voltage/frequency sequence with cpufreq transition notifications.
- Exit tears down ACPI state, frees the frequency table, and clears all per-CPU pointers for the related CPUs.

## Dependencies
- ACPI processor performance library and BIOS `_PSS` objects.
- x86 MSR access for `MSR_FIDVID_CTL` and `MSR_FIDVID_STATUS`.
- SMP helpers such as `smp_call_function_single()` and `work_on_cpu()`.
- Topology helpers for sibling-core sharing.

## Integration Points
- Registers as `"powernow-k8"` and exposes `acpi_processor_get_bios_limit`.
- Can request the `acpi-cpufreq` module when the hardware should no longer use this driver.
- Consumes the companion header `powernow-k8.h` for all register/firmware layout constants.

## Risks
- Transition correctness relies on firmware-provided limits and exact MSR sequencing; bad PSB/ACPI data can cause instability.
- The code treats a stuck pending bit as a hard failure because continued transitions would be unsafe.
- The legacy PSB path is explicitly deprecated and only works for very restricted topologies.
- The transition logic is complex enough that small changes can break voltage-before-frequency ordering.

## Test/Build Signals
- `late_initcall(powernowk8_init)` and `module_exit(powernowk8_exit)` frame the lifecycle.
- Runtime logs distinguish unsupported CPUs, deprecated fallback paths, and transition mismatches.
- The file advertises `CPUFREQ_ASYNC_NOTIFICATION`, signaling that the cpufreq core should expect asynchronous-style behavior around policy notifications.
