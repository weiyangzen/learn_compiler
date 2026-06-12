# Research: sources/linux/include/linux/arm_mpam.h

## Purpose
This header declares Arm Memory Partitioning and Monitoring (MPAM) integration with Linux resctrl, ACPI resource parsing, and MPAM requestor registration.

## Important APIs and Data Structures
`enum mpam_msc_iface` distinguishes real MMIO MSCs from PCC-backed pseudo MSCs. `enum mpam_class_types` classifies resources as cache, memory, or unknown, and `MPAM_CLASS_ID_DEFAULT` names the default class ID. ACPI helpers include `acpi_mpam_parse_resources()` and `acpi_mpam_count_msc()` under `CONFIG_ACPI_MPAM`. `mpam_ris_create()` is available under `CONFIG_ARM64_MPAM_DRIVER`. Resctrl hooks include allocation/monitoring capability checks, CPU default CLOSID/RMID setters, task scheduling hooks, match helpers, RMID index encode/decode, monitor context allocation/free, and no-op enable/disable helpers. `mpam_register_requestor()` lets other requestors advertise PARTID/PMG limits.

## Control Flow
ACPI or driver code discovers MSC resources, creates RIS entries, and registers requestor limits before user-visible resctrl values are finalized. Scheduler and resctrl paths call the declared architecture hooks to set per-task or per-CPU partitioning and monitoring state. Disabled ACPI/driver paths return `-EINVAL` for unsupported resource parsing or RIS creation.

## Dependencies
It includes `linux/acpi.h`, `linux/resctrl_types.h`, and `linux/types.h`, and forward declares `struct mpam_msc` and `struct rdt_resource`. It refers to `struct task_struct` through declarations provided elsewhere in normal kernel include contexts.

## Integration Points
Integration points include ACPI MPAM tables, the Arm64 MPAM driver, Linux resctrl filesystem/resource model, scheduler context-switch hooks, monitoring event contexts, and external requestors that need shared PARTID/PMG sizing.

## Risks
Requestor registration must happen before larger user-space limits are advertised; late failure means the requestor should avoid MPAM use. Incorrect CLOSID/RMID assignment can isolate or account workloads incorrectly. Stubbed `-EINVAL` paths must be handled by generic resctrl code on unsupported configurations.

## Test and Build Signals
Build signals include `CONFIG_ACPI_MPAM` and `CONFIG_ARM64_MPAM_DRIVER`. Runtime signals include ACPI MSC counting, RIS creation, resctrl allocation and monitoring capability exposure, correct CLOSID/RMID scheduling behavior, and requestor registration failures when intentionally late.
