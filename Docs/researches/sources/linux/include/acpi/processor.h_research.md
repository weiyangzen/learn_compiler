# Research: sources/linux/include/acpi/processor.h

## Purpose
Defines Linux ACPI processor data structures and APIs for CPU discovery, C-states/LPI, P-states, throttling, thermal limits, CPPC probing, and CPUfreq integration.

## Important APIs/Data Structures
Important structures include `acpi_processor_cx`, `acpi_lpi_state`, `acpi_processor_power`, `acpi_psd_package`, `acpi_processor_px`, `acpi_processor_performance`, `acpi_processor_throttling`, `acpi_processor_limit`, `acpi_processor_flags`, `acpi_processor`, and `acpi_processor_errata`. APIs cover performance registration, PSD parsing, FFH C-state operations, PPC changes, CPU ID mapping, CPPC probe/exit, throttling, idle, thermal, and invariance setup.

## Control Flow
Kconfig and architecture feature macros select real implementations or stubs. `call_on_cpu()` either invokes a callback directly when already on the target CPU or schedules it with `work_on_cpu()`.

## Dependencies
Includes Linux CPU, CPUfreq, PM QoS, scheduler, SMP, thermal, workqueue, and architecture ACPI headers.

## Integration Points
Central to ACPI CPU hotplug, idle, CPUfreq, thermal cooling, processor device probing, ACPI namespace CPU mapping, and CPPC integration.

## Risks
Shared-domain masks and coordination types must match firmware. C-state and throttling callbacks may run on specific CPUs. Stub paths must preserve caller expectations when optional subsystems are disabled.

## Test/Build Signals
Build matrix should include CPUfreq, processor idle, CPPC, and throttling configs enabled and disabled. Runtime signals include processor device registration, idle-state discovery, CPUfreq limits, thermal cooling registration, and CPU hotplug behavior.
