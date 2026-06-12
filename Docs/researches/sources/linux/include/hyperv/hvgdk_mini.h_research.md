# Research: sources/linux/include/hyperv/hvgdk_mini.h

## Purpose
Provides the compact Hyper-V guest ABI surface: status codes, hypercall identifiers, register numbers, message/event layouts, VP assist structures, and guest mapping/TLB/IPI inputs.

## Important APIs/data structures
Important constants include `HV_STATUS_SUCCESS`, `HV_STATUS_INVALID_HYPERCALL_CODE`, `HV_STATUS_INVALID_HYPERCALL_INPUT`, `HV_STATUS_INVALID_ALIGNMENT`, `HV_STATUS_INVALID_PARAMETER`, `HV_STATUS_ACCESS_DENIED`, `HV_STATUS_INVALID_PARTITION_STATE`, `HV_STATUS_OPERATION_DENIED`, `HV_STATUS_UNKNOWN_PROPERTY`, `HV_STATUS_PROPERTY_VALUE_OUT_OF_RANGE`, `HV_STATUS_INSUFFICIENT_MEMORY`, `HV_STATUS_INVALID_PARTITION_ID`. Key structures include `hv_u128`, `hv_reenlightenment_control`, `hv_tsc_emulation_status`, `hv_tsc_emulation_control`, `hv_output_get_partition_id`, `hv_vpset`, `hv_guest_mapping_flush`, `hv_guest_mapping_flush_list`, `hv_tlb_flush`, `hv_tlb_flush_ex`, `ms_hyperv_tsc_page`, `hv_message_header`, `hv_notification_message_payload`, `hv_message`; enum contracts include `hv_isolation_type`, `hv_interrupt_type`, `hv_message_type`, `hv_register_name`, `hv_mem_host_visibility`, `hv_interrupt_source`, `hv_intercept_type`, `hv_intercept_access_type`. Layout, packing, and field widths are part of the hypercall/message ABI rather than ordinary private C state.

## Control flow
The header has no executable control flow. Runtime code fills these input structures, issues Hyper-V hypercalls or consumes synthetic interrupt/message pages, and decodes returned status, register, intercept, or partition data using the declared layouts.

## Dependencies
Depends on `linux/types.h`, `linux/bits.h` for fixed-width integer, bitmap, page-size, packing, and architecture definitions. It is intended to be shared by architecture and Hyper-V driver code that already understands hypercall transport.

## Integration points
Integration points are Hyper-V hypercall wrappers, nested virtualization code, SynIC/message handling, VP assist-page setup, TLB/IPI helpers, and partition or VP management paths. The exact structure layout must match the Microsoft Hyper-V contract.

## Risks
The main risk is ABI drift: changing field order, alignment, bit numbering, or status/register IDs would corrupt hypercall input/output. Many fields are architecture-specific and packed, so compiler padding and 32/64-bit assumptions matter.

## Test/build signals
Build signals include successful inclusion on supported architectures and no static-assert/layout failures from consumers. Runtime signals include accepted hypercalls, expected `HV_STATUS_*` returns, valid synthetic messages, and stable nested-virtualization behavior.
