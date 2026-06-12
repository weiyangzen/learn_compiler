# Research: sources/linux/include/hyperv/hvhdk_mini.h

## Purpose
Provides a reduced Hyper-V host/partition ABI with partition properties, VP state pages, message formats, intercept data, and dispatch-state structures.

## Important APIs/data structures
Important constants include `HV_MAX_CONTIGUOUS_ALLOCATION_PAGES`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_MASK`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_ANY`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_BYTE`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_WORD`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_DWORD`, `HV_DOORBELL_FLAG_TRIGGER_SIZE_QWORD`, `HV_DOORBELL_FLAG_TRIGGER_ANY_VALUE`, `HV_GENERIC_SET_SHIFT`, `HV_GENERIC_SET_MASK`, `HV_GENERIC_SET_FORMAT`, `HV_PARTITION_VMM_CAPABILITIES_BANK_COUNT`. Key structures include `hv_partition_property_vmm_capabilities`, `hv_input_get_system_property`, `hv_output_get_system_property`, `hv_sleep_state_info`, `hv_input_set_system_property`, `hv_input_enter_sleep_state`, `hv_input_map_stats_page`, `hv_input_map_stats_page2`, `hv_output_map_stats_page`, `hv_input_unmap_stats_page`, `hv_proximity_domain_flags`, `hv_proximity_domain_info`, `hv_deposit_memory`, `hv_input_withdraw_memory`; enum contracts include `hv_generic_set_format`, `hv_scheduler_type`, `hv_stats_area_type`, `hv_stats_object_type`, `hv_partition_property_code`, `hv_snp_status`, `hv_system_property`, `hv_sleep_state`. Layout, packing, and field widths are part of the hypercall/message ABI rather than ordinary private C state.

## Control flow
The header has no executable control flow. Runtime code fills these input structures, issues Hyper-V hypercalls or consumes synthetic interrupt/message pages, and decodes returned status, register, intercept, or partition data using the declared layouts.

## Dependencies
Depends on `hvgdk_mini.h` for fixed-width integer, bitmap, page-size, packing, and architecture definitions. It is intended to be shared by architecture and Hyper-V driver code that already understands hypercall transport.

## Integration points
Integration points are Hyper-V hypercall wrappers, nested virtualization code, SynIC/message handling, VP assist-page setup, TLB/IPI helpers, and partition or VP management paths. The exact structure layout must match the Microsoft Hyper-V contract.

## Risks
The main risk is ABI drift: changing field order, alignment, bit numbering, or status/register IDs would corrupt hypercall input/output. Many fields are architecture-specific and packed, so compiler padding and 32/64-bit assumptions matter.

## Test/build signals
Build signals include successful inclusion on supported architectures and no static-assert/layout failures from consumers. Runtime signals include accepted hypercalls, expected `HV_STATUS_*` returns, valid synthetic messages, and stable nested-virtualization behavior.
