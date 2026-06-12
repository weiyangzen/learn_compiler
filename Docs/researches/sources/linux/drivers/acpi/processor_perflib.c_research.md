# Research: sources/linux/drivers/acpi/processor_perflib.c

## Purpose
This file is the ACPI processor performance-state support library. It parses `_PCT`, `_PSS`, `_PPC`, and `_PSD`, translates them into per-CPU performance structures, and coordinates BIOS performance limits with cpufreq.

## Important APIs/Data Structures
- `ignore_ppc` controls whether platform limits from `_PPC` are honored.
- `acpi_processor_get_platform_limit()` evaluates `_PPC` and updates per-CPU `freq_qos` constraints.
- `acpi_processor_ppc_has_changed()`, `acpi_processor_ppc_init()`, and `acpi_processor_ppc_exit()` are the cpufreq-facing limit handlers.
- `acpi_processor_get_performance_control()` parses `_PCT`; `acpi_processor_get_performance_states()` parses `_PSS`.
- `acpi_processor_get_psd()` parses one `_PSD` coordination package.
- Registration interfaces are `acpi_processor_preregister_performance()`, `acpi_processor_register_performance()`, and `acpi_processor_unregister_performance()`.

## Control Flow
- On policy creation, `acpi_processor_ppc_init()` adds max-frequency QoS requests for all related CPUs, then applies the current `_PPC` limit.
- `acpi_processor_get_performance_info()` requires `_PCT`, loads `_PCT` and `_PSS`, then optionally applies `_PPC`.
- `_PSS` parsing allocates a state array, extracts each package, performs AMD-specific frequency correction, and compacts away invalid frequency entries.
- Preregistration walks all ACPI CPUs, temporarily attaches perf structures, parses `_PSD`, then computes shared CPU masks and coordination types across matching domains.
- Registration for a single CPU sets `pr->performance`, parses the ACPI data, and rolls back on failure.

## Dependencies
- Depends heavily on cpufreq QoS infrastructure and per-CPU `struct acpi_processor_performance` storage.
- On x86, uses CPU feature/MSR access for AMD frequency fixups and for SMM notification support.
- Uses ACPI method evaluation and package extraction helpers extensively.

## Integration Points
- This is the main handoff point between ACPI firmware performance objects and Linux cpufreq drivers.
- `_OST` evaluation in `acpi_processor_ppc_ost()` feeds firmware status back after `_PPC` notifications.
- `acpi_processor_notify_smm()` exposes a one-time SMM handshake used by low-level frequency drivers.

## Risks
- Firmware data quality is a major risk: malformed `_PCT`, `_PSS`, or `_PSD` tables can disable performance control or produce bad domain sharing.
- Coordination setup is all-or-nothing per preregistration pass; one bad CPU domain causes fallback to no sharing semantics.
- `_PPC` can dynamically clamp performance through QoS, so stale requests or missed removals would directly affect system frequency ceilings.

## Test/Build Signals
- Large parts of the file are gated by `CONFIG_X86`; non-x86 builds still keep `_PPC` handling but not the `_PCT/_PSS` registration path.
- Exported symbols indicate this file is a library for cpufreq drivers rather than a self-contained driver.
- Module parameter `ignore_ppc` is a compatibility escape hatch and a useful test toggle.
