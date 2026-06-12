# Research: sources/linux/drivers/acpi/acpi_lpit.c

## Purpose
This file parses the ACPI LPIT table and exposes low-power idle residency counters through sysfs. It supports both memory-mapped counters and FFH/MSR-backed counters.

## Important APIs/Data Structures
`struct lpit_residency_info` stores an ACPI generic address, counter frequency, and optional mapped I/O memory address. Two globals hold the first memory-backed and first FFH-backed residency sources. Main routines are `lpit_read_residency_counter_us()`, `lpit_update_residency()`, `lpit_process()`, exported `lpit_read_residency_count_address()`, and `acpi_init_lpit()`.

## Control Flow
`acpi_init_lpit()` fetches the LPIT table and passes its body to `lpit_process()`, which scans native LPIT entries and records the first system-memory residency counter and the first fixed-hardware residency counter. `lpit_update_residency()` computes the effective frequency, stores the address descriptor, optionally maps I/O memory, and adds the appropriate sysfs file to the CPU root device's `cpuidle` group. Reads from sysfs call `lpit_read_residency_counter_us()`, which either reads I/O memory via `acpi_os_read_iomem()` or uses `rdmsrq_safe()` plus bit masking/shifting for FFH counters.

## Dependencies
The file depends on ACPI LPIT table definitions, CPU sysfs root access, optional `ioremap`, TSC frequency fallback, and x86 MSR access for FFH counters.

## Integration Points
Userspace consumes `low_power_idle_system_residency_us` and `low_power_idle_cpu_residency_us` under the CPU root `cpuidle` group. Other kernel code can fetch the memory-backed residency counter physical address with `lpit_read_residency_count_address()`.

## Risks
Only the first matching entry of each space type is used. Sysfs file creation errors are silently ignored, which keeps boot tolerant but can hide missing visibility. Frequency fallback to TSC-derived values is best-effort. Mapped I/O memory is not explicitly torn down in this file, so the expectation is that the residency source is effectively permanent for system lifetime.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_LPIT` and x86_64. Runtime verification requires a present LPIT table, visible `cpuidle` residency attributes, valid counter reads, and a successful exported address lookup for memory-backed counters.
