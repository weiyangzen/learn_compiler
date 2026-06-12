# Research: sources/linux/drivers/platform/x86/amd/hfi/hfi.c

## Purpose
`hfi.c` implements AMD Heterogeneous Core Hardware Feedback support. It parses PCCT shared memory ranking data, maps it to CPUs, enables workload classification MSRs per CPU, updates scheduler ITMT priorities, and exposes ranking details in debugfs.

## Important APIs/Data Structures
`struct amd_shmem_info` models the PCC shared memory ranking table. `struct amd_hfi_data` stores PCCT/PCC and debugfs state. Per-CPU `struct amd_hfi_cpuinfo` holds APIC ID, class count, IPCC score array, and performance/efficiency class rankings. Important APIs include `cpuid_eax`, `acpi_get_table`, `acpi_os_ioremap`, `wrmsrq_on_cpu`, `cpuhp_setup_state`, `sched_set_itmt_core_prio`, and `debugfs_create_file`.

## Control Flow
Module init verifies ACPI is active and AMD heterogeneous/workload-class CPU features are present, then registers a simple platform device and driver. Probe allocates per-CPU class arrays using CPUID leaf `0x80000027`, parses the first PCCT PCC slave entry, copies shared memory, validates signature/version, walks bitmap data by APIC ID, fills per-CPU ranking tables, updates scheduler IPCC scores, registers CPU hotplug callbacks, schedules ITMT support enablement, and creates debugfs output. CPU online/offline callbacks toggle workload classification MSRs and reset HRST. Suspend disables classification for online CPUs; resume re-enables it.

## Dependencies
The driver depends on ACPI PCCT/PCC definitions, AMD CPUID/MSR features, scheduler multicore priority support, CPU hotplug, per-CPU storage, and debugfs.

## Integration Points
It integrates with scheduler core-priority ordering through ITMT, CPU hotplug, ACPI platform matching for `AMDI0104`, and debugfs under `arch_debugfs_dir/amd_hfi/class_capabilities`.

## Risks
The PCCT parser assumes the first PCCT subspace entry is the HFI table and uses compact table indexing that must match firmware layout exactly. CPU hotplug state ID is not stored for teardown. Metadata parsing continues when APIC IDs are missing, which can leave partial rankings.

## Test/Build Signals
Build requires ACPI, CPU_SUP_AMD, and `SCHED_MC_PRIO`. Runtime validation should check feature gating, PCCT table version 2 parsing, CPU online/offline MSR writes, scheduler priority changes, suspend/resume classification restore, and debugfs ranking output.
