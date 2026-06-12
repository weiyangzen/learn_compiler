# Research: sources/linux/drivers/acpi/acpi_pad.c

## Purpose
This file implements the ACPI Processor Aggregator driver. Its current policy mechanism is logical CPU idling: it creates kernel threads that deliberately keep selected CPUs in deep idle states to satisfy firmware-directed processor aggregation requests.

## Important APIs/Data Structures
Global control state includes `idle_pct`, `round_robin_time`, `ps_tsks[]`, `ps_tsk_num`, `cpu_weight[]`, `tsk_in_cpu[]`, and the `pad_busy_cpus_bits` mask. Important routines are `power_saving_mwait_init()`, `round_robin_cpu()`, `power_saving_thread()`, `create_power_saving_task()`, `destroy_power_saving_task()`, `set_power_saving_task_num()`, `acpi_pad_idle_cpus()`, `acpi_pad_idle_cpus_num()`, sysfs attribute handlers for `rrtime`, `idlepct`, and `idlecpus`, plus the ACPI notify/probe/remove/init paths identified by grep.

## Control Flow
At runtime, each power-saving kthread is pinned via a round-robin policy to a chosen CPU and repeatedly enters `mwait_idle_with_hints()` until it has consumed the configured idle percentage for the interval. If needed, it sleeps briefly to preserve RT scheduling starvation safeguards. CPU assignment avoids HT siblings when possible and rebalances based on per-CPU weight. Sysfs writes adjust round-robin cadence, idle percentage, and number of idled CPUs. ACPI notifications from the Processor Aggregator device drive recalculation through `acpi_pad_pur()`/`acpi_pad_handle_notify()`, while probe/remove wire the driver to a platform device and expose the sysfs knobs.

## Dependencies
The file depends on x86 MWAIT/CPUID support, CPU topology and hotplug APIs, the platform bus, ACPI notification delivery, kthreads, perf low-power callbacks, tick broadcast support, and optional Xen detection.

## Integration Points
Firmware integration is through the Processor Aggregator ACPI device and its control/status methods. Userspace can observe and tune behavior through the driver sysfs attributes.

## Risks
This driver manipulates CPU scheduling and low-power entry directly, so architecture assumptions are strong. TSC stability handling is explicitly called out because some CPUs halt TSC in idle. The use of RT-priority kthreads plus manual MWAIT loops means regressions can impact system responsiveness or accounting. CPU placement logic is complex and lock-sensitive.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_PROCESSOR_AGGREGATOR`, producing module `acpi_pad`. Runtime checks include successful MWAIT capability detection, kthread creation/destruction, sysfs knob behavior, ACPI notify handling, and observable idling of the requested number of CPUs without leaving stale CPU assignments.
