# Research: sources/linux/include/hyperv/hvgdk.h

## Purpose
Defines Hyper-V guest development kit structures and constants used by Linux guests for enlightened VMCS/VMCB state, nested virtualization assist pages, and GPA unmap hypercall input.

## Important APIs/data structures
Important constants include `HV_LINUX_VENDOR_ID`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_NONE`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_IO_BITMAP`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_MSR_BITMAP`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_GRP2`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_GRP1`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_PROC`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_EVENT`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_ENTRY`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_EXCPN`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CRDR`, `HV_VMX_ENLIGHTENED_CLEAN_FIELD_CONTROL_XLAT`. Key structures include `hv_enlightened_vmcs`, `hv_vmcb_enlightenments`, `__packed`, `hv_partition_assist_pg`, `hv_input_unmap_gpa_pages`. Layout, packing, and field widths are part of the hypercall/message ABI rather than ordinary private C state.

## Control flow
The header has no executable control flow. Runtime code fills these input structures, issues Hyper-V hypercalls or consumes synthetic interrupt/message pages, and decodes returned status, register, intercept, or partition data using the declared layouts.

## Dependencies
Depends on `hvgdk_mini.h`, `hvgdk_ext.h` for fixed-width integer, bitmap, page-size, packing, and architecture definitions. It is intended to be shared by architecture and Hyper-V driver code that already understands hypercall transport.

## Integration points
Integration points are Hyper-V hypercall wrappers, nested virtualization code, SynIC/message handling, VP assist-page setup, TLB/IPI helpers, and partition or VP management paths. The exact structure layout must match the Microsoft Hyper-V contract.

## Risks
The main risk is ABI drift: changing field order, alignment, bit numbering, or status/register IDs would corrupt hypercall input/output. Many fields are architecture-specific and packed, so compiler padding and 32/64-bit assumptions matter.

## Test/build signals
Build signals include successful inclusion on supported architectures and no static-assert/layout failures from consumers. Runtime signals include accepted hypercalls, expected `HV_STATUS_*` returns, valid synthetic messages, and stable nested-virtualization behavior.
