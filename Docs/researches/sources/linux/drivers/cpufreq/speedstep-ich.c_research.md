# Research: sources/linux/drivers/cpufreq/speedstep-ich.c

## Purpose
This file provides a chipset-specific Intel SpeedStep driver for older mobile processors whose frequency state is controlled through ICH-M southbridge power-management I/O registers rather than direct MSR-only control.

## Important APIs/Data Structures
- `speedstep_chipset_dev` and `pmbase` track the LPC/PM PCI device and its PMBASE register.
- `speedstep_freqs[]` is a two-entry `cpufreq_frequency_table` for `SPEEDSTEP_LOW` and `SPEEDSTEP_HIGH`.
- `speedstep_find_register()`, `speedstep_activate()`, and `speedstep_detect_chipset()` locate and enable the chipset control path.
- `speedstep_set_state()` performs the low/high transition by updating PM I/O registers at offsets `0x20` and `0x50`.
- `speedstep_driver` exposes `.init`, `.get`, and `.target_index` to CPUFreq.

## Control Flow
- `speedstep_init()` validates the CPU family, uses `speedstep_detect_processor()` from the shared library, detects a supported ICH2-M/3-M/4-M southbridge, enables SpeedStep registers, finds PMBASE, and registers the driver.
- `speedstep_cpu_init()` narrows the policy cpumask to SMT siblings on SMP, then uses `speedstep_get_freqs()` to discover low/high frequencies and transition latency.
- `speedstep_target()` picks an online CPU in the policy domain and invokes `_speedstep_set_state()` through `smp_call_function_single()`.
- `speedstep_get()` also executes on the target CPU because the shared library measures live CPU state.

## Dependencies
- PCI config-space access from `<linux/pci.h>`.
- CPUFreq core plus x86 CPU matching.
- Shared processor detection and frequency probing from `speedstep-lib.h` / `speedstep-lib.c`.

## Integration Points
- Installs a conventional CPUFreq driver named `speedstep-ich`.
- Relies on the shared SpeedStep library for CPU identification and for converting state toggles into concrete frequency values.
- Uses topology sibling masks to define the policy domain on SMP systems.

## Risks
- Southbridge detection is fragile and hard-coded to a small set of Intel PCI IDs.
- Register programming is legacy and timing-sensitive; bad PMBASE discovery or unexpected chipset revisions can break transitions.
- Frequency switching is binary only, which limits governor behavior compared with richer tables.

## Test/Build Signals
- Initialized by `module_init(speedstep_init)` and cleaned up by `module_exit(speedstep_exit)`.
- Working systems should show two detected frequencies and a valid transition latency from `speedstep_get_freqs()`.
- Common failure signals are missing PCI matches, disabled PMBASE, or inability to activate the SpeedStep register block.
