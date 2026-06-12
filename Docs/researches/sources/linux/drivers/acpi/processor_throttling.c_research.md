# Research: sources/linux/drivers/acpi/processor_throttling.c

## Purpose
This file implements ACPI processor throttling, including legacy FADT duty-cycle throttling and modern `_PTC/_TSS/_TPC/_TSD` control. It exposes throttling state to the rest of the processor stack and coordinates shared-domain T-state changes across CPUs.

## Important APIs/Data Structures
- `ignore_tpc` controls whether firmware `_TPC` platform limits are honored.
- `struct acpi_processor_throttling` inside each processor object holds state arrays, control/status registers, domain info, and function pointers.
- `_TSD` parsing and domain construction are managed by `acpi_processor_get_tsd()` and `acpi_processor_update_tsd_coord()`.
- Hardware access paths are split between FADT (`acpi_processor_get_throttling_fadt()`, `acpi_processor_set_throttling_fadt()`) and `_PTC/_TSS` (`acpi_processor_get_throttling_ptc()`, `acpi_processor_set_throttling_ptc()`).
- Public interfaces include `acpi_processor_get_throttling_info()`, `acpi_processor_set_throttling()`, `acpi_processor_tstate_has_changed()`, and `acpi_processor_reevaluate_tstate()`.

## Control Flow
- Initialization first computes cross-CPU T-state coordination from previously parsed `_TSD` data; failures degrade to one-CPU `SW_ALL` semantics.
- Per-CPU throttling discovery tries `_PTC`, `_TSS`, and `_TPC` together; on any failure it falls back to legacy FADT duty-cycle registers.
- Successful discovery then parses `_TSD`, rejects known chipset errata, marks throttling active, reads the current state, and forces the CPU back to T0.
- `__acpi_processor_set_throttling()` computes a safe target via prechange notifiers, applies the hardware state on one CPU or every CPU in the shared map depending on coordination type, then posts the resulting state back to all affected processors.
- `_TPC` notification handling reevaluates the platform limit and forces the current state into compliance if needed.

## Dependencies
- Uses ACPI method evaluation for `_PTC`, `_TSS`, `_TPC`, and `_TSD`, plus FADT fields for the legacy path.
- Depends on per-CPU processor state, cpumasks, CPU hotplug safety, and x86 MSR helpers for fixed-hardware throttling.

## Integration Points
- The main processor driver invokes initialization at module bring-up and refresh hooks on ACPI notifications and CPU online/offline events.
- The thermal module stacks its cooling states on top of this file’s throttling states.
- Shared-domain semantics parallel the `_PSD` handling in perflib, but specifically for T-states.

## Risks
- Firmware inconsistencies across CPUs in the same throttling domain trigger degraded sharing behavior or outright invalidation.
- The code mixes several hardware backends and synchronization styles; wrong CPU targeting or stale shared masks would misprogram throttling.
- `call_on_cpu()` usage assumes the target CPU is online and stable; hotplug races are explicitly guarded but remain high-consequence.

## Test/Build Signals
- Behavior differs materially between the FADT path and the `_PTC/_TSS` path, so both need coverage.
- `ignore_tpc` is an exposed compatibility parameter for broken BIOS limit reporting.
- Presence of x86-specific MSR helpers means non-x86 builds exercise only the system-I/O subset of fixed-hardware support.
