# Research: sources/linux/drivers/xen/xen-acpi-processor.c

## Purpose
This file uploads ACPI processor power-management information from dom0 to the Xen hypervisor. It translates ACPI C-state and P-state data into Xen platform-op structures so Xen can manage physical CPU idle and frequency policy.

## Important APIs and Data Structures
Important helpers include `push_cxx_to_hypervisor()`, `push_pxx_to_hypervisor()`, `upload_pm_data()`, `check_acpi_ids()`, and `xen_upload_processor_pm_data()`. State is tracked with `acpi_ids_done`, `acpi_id_present`, `acpi_id_cst_present`, `acpi_psd`, and per-CPU `acpi_perf_data`. `no_hypercall` module parameter allows parsing without issuing platform hypercalls.

## Control Flow
Device init runs only in the initial domain. It queries Xen for the maximum ACPI ID, allocates bitmaps and per-CPU performance data, preregisters ACPI processor performance, gathers performance info for possible CPUs, uploads data for known processors, then walks ACPI namespace to catch physical CPUs hidden from dom0's vCPU set. C-state upload converts ACPI Cx entries into `xen_processor_cx` arrays. P-state upload copies PCT/PSS/PSD/PPC data into `xen_processor_performance`. Resume schedules a work item from syscore resume to reupload data outside atomic context.

## Dependencies
The file depends on ACPI processor core, cpufreq shared-type definitions, Xen platform hypercalls, CPU masks, percpu storage, syscore suspend/resume hooks, and dom0 detection.

## Integration Points
It runs before cpufreq drivers through `device_initcall()`. ACPI processor objects and performance tables provide source data, while Xen consumes it through `XENPF_set_processor_pminfo`. The resume syscore hook reestablishes hypervisor PM data after suspend.

## Risks
The code must handle dom0 vCPU count differing from physical CPU count, requiring ACPI namespace walking and backup processor data. Bitmap sizes use ACPI IDs rather than CPU masks to avoid truncation. Hypervisor `-EINVAL` and `-ENOSYS` are treated differently from other errors. Resume reupload is deferred because ACPI parsing is not safe in syscore atomic context. Missing or partial P-state fields cause upload skip.

## Test and Build Signals
Build requires Xen platform interfaces, ACPI processor support, and cpufreq-related structures. Runtime signals include "Uploading Xen processor PM info", successful Cx/Px debug output, no allocation failures for ACPI ID bitmaps, correct behavior when `off=1`, and successful reupload after resume.
