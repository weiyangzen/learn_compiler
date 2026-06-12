# Research: sources/linux/drivers/cpufreq/virtual-cpufreq.c

## Purpose
This file implements a paravirtualized CPUFreq driver for guests exposing a `qemu,virtual-cpufreq` MMIO device. It treats guest-visible performance values as frequencies, programs them via MMIO, and publishes scheduler frequency-invariance data from the same virtual source.

## Important APIs/Data Structures
- The MMIO register layout is documented in-file and split per vCPU with `PER_CPU_OFFSET`.
- Global `base` is the MMIO mapping; `perftbl_num_entries` is stored per CPU.
- `virt_cpufreq_get_freq_info()` either builds a discrete `cpufreq_frequency_table` from the perf table or exposes a min/max perf range when the hypervisor supplies only one max-perf entry.
- `virt_scale_freq_tick()` registers as a topology frequency-scale source and updates `arch_freq_scale` from the current virtual performance state.
- `cpufreq_virt_driver` implements `.target`, `.fast_switch`, `.verify`, `.online`, and `.offline`.

## Control Flow
- Probe maps the MMIO resource, validates `perftbl_len` for every possible CPU, stores per-CPU table lengths, and registers the CPUFreq driver.
- `virt_cpufreq_cpu_init()` reads either the frequency table or range, discovers all CPUs in the same virtual performance domain, disables “DVFS from any CPU”, enables fast switching, and installs the virtual frequency-invariance source.
- Target changes write the requested performance value to the `set_perf` register and wrap the operation with CPUFreq transition notifications.
- Exit removes the scale-frequency source and frees any allocated frequency table.

## Dependencies
- CPUFreq core.
- Architecture topology frequency scaling infrastructure from `<linux/arch_topology.h>`.
- Device tree/platform infrastructure for the MMIO device.

## Integration Points
- Presents a guest-visible CPUFreq policy while relying entirely on a VMM-provided MMIO protocol.
- Updates scheduler frequency invariance using a custom `SCALE_FREQ_SOURCE_VIRT`, which matters for task placement and utilization scaling.
- Groups policies by the hypervisor-defined `perf_domain` register.

## Risks
- The driver assumes the VMM uses “frequency” units consistently enough for CPUFreq policy and scheduler scaling.
- If the MMIO protocol is inconsistent across CPUs or domains, the policy grouping and range/table construction will be wrong.
- The `.offline` callback intentionally avoids full teardown so shared resources survive lightweight hotplug transitions.

## Test/Build Signals
- Registered at `postcore_initcall()` through a platform driver matched on `qemu,virtual-cpufreq`.
- Positive signals are valid per-CPU perf-table lengths, successful CPUFreq registration, and scheduler frequency scaling updates.
- Validation should cover both single-entry range mode and discrete-table mode plus cross-CPU sharing-domain discovery.
