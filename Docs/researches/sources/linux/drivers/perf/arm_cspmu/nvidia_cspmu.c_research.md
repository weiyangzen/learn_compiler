# Research: sources/linux/drivers/perf/arm_cspmu/nvidia_cspmu.c

## Purpose
`nvidia_cspmu.c` is the NVIDIA backend for the generic Arm CoreSight Architecture PMU driver. It supplies NVIDIA product-specific event tables, format attributes, PMU naming, filter defaults, validation rules, and special PCIe target address-filter handling.

## Important APIs/Data Structures
`struct nv_cspmu_ctx` stores the PMU name, event/format arrays, filter masks/defaults, filter callback pointers, optional private data, and optional data initialization. `struct nv_cspmu_match` maps PMIIDR product IDs to name patterns, name formats, context templates, and optional operation overrides. Event arrays cover SCF, MCF-style PCIe/NVLink/CNVLink, UCF, PCIe v2 source, PCIe target, and generic fallback events.

Filter helpers include default `config1`/`config2` masking, UCF source/destination expansion, PCIe v2 BDF-vs-root-port logic, and PCIe target port/address filter encoding. `struct pcie_tgt_data` owns eight address filter slots and the mapped address-filter register block; each `pcie_tgt_addr_filter` tracks refcount, base, and mask.

## Control Flow
Module init registers a NVIDIA implementer descriptor with the generic CoreSight PMU driver. During generic probe, `nv_cspmu_init_ops()` allocates context, finds the first product match using PMIIDR product/variant/revision masks or falls back to generic, copies the template context, formats the PMU name by socket and optional ACPI `instance_id`, stores context, installs NVIDIA callbacks, and initializes product-private data when required.

For ordinary NVIDIA PMUs, generic event start calls `nv_cspmu_set_ev_filter()` and optionally `nv_cspmu_set_cc_filter()` to write PMEVFILTR, PMEVFILT2R, or PMCCFILTR. PCIe v2 validation enforces mutual exclusion between root-port and BDF filtering, requires group siblings to share the same BDF filter, and rejects active events with conflicting BDF values. PCIe target PMUs reinterpret `config` as event type plus destination root-port/address-enable fields, optionally allocate an address-filter slot, program external address filter registers, and reset those slots when events stop.

## Dependencies
The backend depends on `arm_cspmu.h`, Linux module/property/topology/MMIO APIs, ACPI-associated device lookup from the generic driver, ACPI memory-resource parsing for PCIe target address filters, and generic backend registration.

## Integration Points
The backend integrates only through `arm_cspmu_impl_register()` and callback replacement in `struct arm_cspmu_impl_ops`. The generic driver still owns PMU registration, IRQs, counters, CPU affinity, and default event lifecycle. Sysfs integration is via NVIDIA event and format arrays returned from backend callbacks.

## Risks
Product dispatch is table-driven and must stay aligned with NVIDIA PMIIDR values; unmatched products fall back to generic event/filter exposure. Socket-based naming depends on associated CPU topology, and instance-specific naming depends on ACPI `instance_id`. PCIe target address filters are a scarce shared resource with refcounts; incorrect reset or duplicate matching would leak or disable filters. PCIe v2 BDF filtering is global, so mixed BDF values must be rejected. Several filters default to "all" when users pass zero, which is convenient but can surprise raw-event users expecting literal zero.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_NVIDIA_CORESIGHT_PMU_ARCH_SYSTEM_PMU` and exported generic symbols. Runtime signals include PMU names such as `nvidia_pcie_pmu_<socket>`, `nvidia_pcie_pmu_<socket>_rc_<id>`, `nvidia_pcie_tgt_pmu_<socket>_rc_<id>`, and `nvidia_uncore_pmu_<id>`, with matching sysfs events/formats. Tests should cover default filters, UCF zero-filter expansion, PCIe v2 BDF validation failures, PCIe target address slot exhaustion, and filter reset after event deletion.
