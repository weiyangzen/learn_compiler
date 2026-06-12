# Research: sources/linux/drivers/hwtracing/coresight/coresight-trbe.c

## Purpose
This file implements the Arm Trace Buffer Extension (TRBE) as a per-CPU CoreSight system-memory sink for perf-based ETE tracing. It manages per-CPU TRBE discovery, AUX buffer mapping, TRBE register programming, maintenance interrupts, wrap handling, erratum workarounds, and CPU hotplug.

## Important APIs/Data Structures
Important structures include `struct trbe_buf`, `struct trbe_cpudata`, and `struct trbe_drvdata`. Core perf sink callbacks are `arm_trbe_alloc_buffer()`, `arm_trbe_free_buffer()`, `arm_trbe_enable()`, `arm_trbe_disable()`, and `arm_trbe_update_buffer()`, wired through `arm_trbe_cs_ops`. IRQ and wrap handling use `arm_trbe_irq_handler()`, `trbe_get_fault_act()`, `trbe_handle_overflow()`, and `trbe_stop_and_truncate_event()`. CPU setup uses `arm_trbe_probe_cpu()`, `arm_trbe_register_coresight_cpu()`, and hotplug callbacks.

## Control Flow
Platform probe rejects KPTI-style unmapped kernel-at-EL0 configurations, obtains a per-CPU PPI IRQ, allocates per-CPU handles, probes supported CPUs, registers one CoreSight percpu sink per supported CPU, enables percpu IRQs, and installs CPU hotplug state. Buffer allocation vmaps perf AUX pages and initializes software base/limit/write pointers. Enable computes a safe writable subrange from perf head/tail/wakeup, pads alignment gaps with ETE ignore packets, applies TRBE erratum workarounds, stores the perf handle in per-CPU state, and programs TRBE system registers in fill mode. IRQ handling disables tracing, classifies faults as wrap, spurious, or fatal, updates or truncates perf AUX output, and re-enables TRBE when possible. Update-buffer disables TRBE safely, handles pending IRQ state, computes trace size, and advances snapshot heads.

## Dependencies
TRBE depends on arm64 system registers, CPU feature and errata capability infrastructure, KVM TRBE enable/disable hooks, perf AUX APIs, CoreSight ETM perf sink configuration, per-CPU IRQ APIs, CPU hotplug, device tree or ACPI platform matching, and helper functions from `coresight-trbe.h`.

## Integration Points
TRBE registers per-CPU CoreSight sinks through `coresight_set_percpu_sink()`, pairing with per-CPU ETE sources. It integrates with perf via raw CoreSight format flags, AUX output begin/end/skip/flag operations, and `etm_perf_sink_config()`. It coordinates with CPU hotplug so TRBE devices appear and disappear with CPU availability.

## Risks
This is a high-risk concurrency and hardware-bound file. Races between IRQ handling and perf event stop are mitigated by disabling TRBE and clearing per-CPU handles, but regressions can cause use-after-free of perf handles. Buffer limit computation must avoid overwriting unread AUX data, must satisfy TRBE alignment, and must preserve space for errata that overwrite or write out of range. Fatal faults, stage aborts, or unsupported alignment disable or truncate tracing. KPTI incompatibility is an explicit probe-time limitation.

## Test/Build Signals
Build signals require arm64 TRBE register definitions, CoreSight ETM perf, CPU hotplug, and platform driver support. Runtime signals include per-CPU `trbeN` sink registration, `align` and `flag` sysfs attributes, successful perf ETE sessions with `PERF_AUX_FLAG_CORESIGHT_FORMAT_RAW`, wrap events reported as `PERF_AUX_FLAG_COLLISION`, correct truncation on no space or fatal faults, and CPU hotplug enable/disable without IRQ leaks.
