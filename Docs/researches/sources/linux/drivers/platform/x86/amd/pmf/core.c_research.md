# Research: sources/linux/drivers/platform/x86/amd/pmf/core.c

## Purpose
`core.c` is the main AMD PMF driver. It maps the PMF SMU command registers, implements command transport, initializes ACPI/platform features, periodically fetches metrics for dynamic policy engines, exports NPU metrics, and handles PM lifecycle reinitialization.

## Important APIs/Data Structures
The primary state is `struct amd_pmf_dev`. Important functions include `amd_pmf_send_cmd()`, `amd_pmf_set_dram_addr()`, `amd_pmf_init_metrics_table()`, `amd_pmf_get_npu_data()`, `amd_pmf_init_features()`, and `amd_pmf_deinit_features()`. Module parameters include `metrics_table_loop_ms`, `force_load`, and `smart_pc_support`.

## Control Flow
Probe matches ACPI IDs, optionally rejects force-load-only legacy ID `AMDI0100`, validates the root PCI ID, reads and maps the PMF base address via SMN registers, initializes locks, calls `apmf_acpi_init()`, registers debugfs, initializes runtime features, installs ACPI handlers, sends heartbeat-on-load when supported, and stores the global device pointer. Metrics work transfers the firmware metrics table, computes socket power, then runs Auto Mode or CnQF transitions. PM callbacks restore DRAM addresses, suspend/resume Smart PC work, send SBIOS heartbeat events, and reinitialize the TEE policy engine after hibernation restore.

## Dependencies
The file depends on ACPI, PCI, AMD SMN/node helpers, power supply notifications, platform profile support, debugfs, workqueues, TEE-backed Smart PC helpers, and PMF ACPI/feature helpers.

## Integration Points
It binds ACPI IDs `AMDI0100`, `AMDI0102`, `AMDI0103`, `AMDI0105`, `AMDI0107`, and `AMDI0108`. It creates debugfs `amd_pmf/current_power_limits` for PMF interface v1, registers the CnQF attribute group, exports `amd_pmf_get_npu_data()` in namespace `AMD_PMF`, and coordinates ACPI, SPS, Auto Mode, CnQF, and Smart PC features.

## Risks
Global `pmf_device` assumes one active PMF device. Metrics DMA-like buffer setup uses `virt_to_phys()` on a devm allocation and must be reprogrammed after resume/restore. Feature selection order gives Smart PC priority over Auto Mode/CnQF. Power-source notifications and metrics work share state and require locking.

## Test/Build Signals
Runtime tests should cover ACPI probe gating, SMU command success/failure, PMF base mapping, APMF initialization, feature selection, power-source notifier behavior, periodic metrics work, suspend/resume/hibernate paths, NPU metrics export on supported CPUs, and clean remove.
