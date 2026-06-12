# Research: sources/linux/include/hyperv/hvhdk.h

## Purpose
Declares the broader Hyper-V host/partition ABI for partition creation, processor state, intercept messages, SynIC state, timers, ports, GPA mapping, and virtual processor management.

## Important APIs/data structures
Important constants include `HV_X64_REGISTER_CLASS_GENERAL`, `HV_X64_REGISTER_CLASS_IP`, `HV_X64_REGISTER_CLASS_XMM`, `HV_X64_REGISTER_CLASS_SEGMENT`, `HV_X64_REGISTER_CLASS_FLAGS`, `HV_VP_REGISTER_PAGE_VERSION_1`, `HV_VP_REGISTER_PAGE_MAX_VECTOR_COUNT`, `HV_PARTITION_PROCESSOR_FEATURES_BANKS`, `HV_PARTITION_SYNTHETIC_PROCESSOR_FEATURES_BANKS`, `HV_MAKE_COMPATIBILITY_VERSION`, `HV_COMPATIBILITY_21_H2`, `HV_PARTITION_ISOLATION_TYPE_NONE`. Key structures include `hv_stats_page`, `hv_vp_register_page`, `hv_u128`, `hv_x64_segment_register`, `hv_partition_creation_properties`, `hv_input_create_partition`, `hv_proximity_domain_info`, `hv_output_create_partition`, `hv_input_initialize_partition`, `hv_input_finalize_partition`, `hv_input_delete_partition`, `hv_input_get_partition_property`, `hv_output_get_partition_property`, `hv_input_set_partition_property`; enum contracts include `hv_partition_property_code`, `hv_vp_state_page_type`, `hv_port_type`, `hv_interrupt_type`, `hv_get_set_vp_state_type`, `hv_intercept_access_type`, `hv_cache_type`, `hv_vp_dispatch_state`. Layout, packing, and field widths are part of the hypercall/message ABI rather than ordinary private C state.

## Control flow
The header has no executable control flow. Runtime code fills these input structures, issues Hyper-V hypercalls or consumes synthetic interrupt/message pages, and decodes returned status, register, intercept, or partition data using the declared layouts.

## Dependencies
Depends on `linux/build_bug.h`, `hvhdk_mini.h`, `hvgdk.h` for fixed-width integer, bitmap, page-size, packing, and architecture definitions. It is intended to be shared by architecture and Hyper-V driver code that already understands hypercall transport.

## Integration points
Integration points are Hyper-V hypercall wrappers, nested virtualization code, SynIC/message handling, VP assist-page setup, TLB/IPI helpers, and partition or VP management paths. The exact structure layout must match the Microsoft Hyper-V contract.

## Risks
The main risk is ABI drift: changing field order, alignment, bit numbering, or status/register IDs would corrupt hypercall input/output. Many fields are architecture-specific and packed, so compiler padding and 32/64-bit assumptions matter.

## Test/build signals
Build signals include successful inclusion on supported architectures and no static-assert/layout failures from consumers. Runtime signals include accepted hypercalls, expected `HV_STATUS_*` returns, valid synthetic messages, and stable nested-virtualization behavior.
