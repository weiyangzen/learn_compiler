# Research: sources/linux/drivers/platform/x86/amd/pmf/pmf.h

## Purpose
`pmf.h` is the private AMD PMF interface header. It defines firmware function IDs, SMU message IDs, policy action IDs, shared structures for ACPI/APTS data, metrics tables, Auto Mode, CnQF, Smart PC/TEE policy data, and cross-file prototypes.

## Important APIs/Data Structures
Core structures include `struct amd_pmf_dev`, `struct smu_pmf_metrics`, `struct smu_pmf_metrics_v2`, `struct apmf_verify_interface`, `struct apmf_sbios_req*`, `struct amd_pmf_static_slider_granular`, `struct auto_mode_mode_config`, `struct cnqf_config`, `struct ta_pmf_enact_table`, and custom BIOS input ring-buffer types. The header declares helper APIs for ACPI calls, platform profiles, metrics, Auto Mode, CnQF, Smart PC, and TEE paths.

## Control Flow
`core.c` allocates and initializes `struct amd_pmf_dev`; all PMF feature files use this shared state to query APMF, send SMU commands, register platform profiles, collect metrics, and enact policy actions.

## Dependencies
The header depends on ACPI, AMD PMF IO UAPI, circular buffers, input, platform devices, platform profiles, TEE-related opaque structures, and power/sensor definitions used by sources.

## Integration Points
It is the contract among `core.c`, `acpi.c`, `auto-mode.c`, `cnqf.c`, `spc.c`, and other PMF files built by the Makefile. It also defines the exported NPU metrics interface namespace data used by external consumers.

## Risks
Many structures are packed firmware ABI layouts, so field order and size are critical. The `amd_pmf_dev` structure aggregates locks, work items, firmware buffers, TEE state, platform-profile state, and ring buffers; changes can have wide effects.

## Test/Build Signals
Build all PMF files together and validate packed structure sizes against firmware expectations where possible. Runtime signals include correct APMF version detection, metrics table sizing by CPU ID, policy buffer handling, and feature-specific state initialization.
