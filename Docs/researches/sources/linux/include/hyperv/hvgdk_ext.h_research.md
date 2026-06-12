# Research: sources/linux/include/hyperv/hvgdk_ext.h

## Purpose
Extends the Hyper-V guest contract with isolation, synthetic timer, hypervisor register, and VP assist-page structures that are shared with architecture code.

## Important APIs/data structures
Important constants include `HV_EXT_CALL_QUERY_CAPABILITIES`, `HV_EXT_CALL_MEMORY_HEAT_HINT`, `HV_EXT_CAPABILITY_MEMORY_COLD_DISCARD_HINT`, `HV_MEMORY_HINT_MAX_GPA_PAGE_RANGES`, `HV_EXT_MEMORY_HEAT_HINT_TYPE_COLD_DISCARD`. Key structures include `hv_memory_hint`. Layout, packing, and field widths are part of the hypercall/message ABI rather than ordinary private C state.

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
