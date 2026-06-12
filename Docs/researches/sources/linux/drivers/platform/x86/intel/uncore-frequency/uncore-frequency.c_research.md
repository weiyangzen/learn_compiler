# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/uncore-frequency.c

## Purpose
This module exposes Intel uncore frequency limits and current uncore frequency through the shared uncore-frequency sysfs layer using package/die-scoped MSRs. It supports older platforms where MSR `0x620` controls min/max uncore ratios and MSR `0x621` reports current ratio.

## Important APIs/data structures
Global state includes `uncore_instances`, one `struct uncore_data` per logical die, `uncore_cpu_mask` for the selected control CPU per die, and a dynamic CPU hotplug state. Core callbacks are `uncore_read_control_freq()`, `uncore_write_control_freq()`, `uncore_read_freq()`, and dispatcher `uncore_read()`. It registers `uncore_read` and `uncore_write_control_freq` with `uncore_freq_common_init()`.

## Control flow
`intel_uncore_init()` rejects hypervisors, matches an Intel CPU model table, allocates die entries, initializes the common uncore layer, registers CPU hotplug callbacks, and installs a PM notifier. CPU online selects the first online CPU in a die as the MSR control CPU and adds a sysfs entry. CPU offline either switches to another CPU in the die or removes that die entry. Resume/restore notification rewrites any stored MSR limit values.

## Dependencies
The file depends on CPU topology, CPU hotplug, PM notifier, x86 CPU matching, MSR helpers, bitfield helpers, and `uncore-frequency-common.h`. The CPU ID table lists many Intel client and server models through `X86_MATCH_VFM()`.

## Integration points
The driver imports the `INTEL_UNCORE_FREQUENCY` namespace and uses the common uncore-frequency sysfs implementation for object creation/removal. It integrates with CPU hotplug to maintain a valid target CPU for die-scoped MSR access and with suspend/resume to restore driver-written limits.

## Risks
MSR access depends on a live control CPU; offline races are handled through CPU hotplug but failed `rdmsrq_on_cpu()` or `wrmsrq_on_cpu()` propagate to sysfs operations. The PM notifier returns early if it sees an invalid or unstored entry, which can skip later entries. Frequency inputs are truncated to 100 MHz ratio units and rejected if zero or larger than the MSR field.

## Test/build signals
Build requires x86 MSR and CPU topology support plus the common uncore-frequency module. Runtime validation is visible through created per-die sysfs entries, successful hotplug add/remove behavior, and restored MSR limits after suspend or hibernation.
