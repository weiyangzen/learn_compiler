# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/vmid.h

## Purpose
`vmid.h` defines the hardware VMID abstraction used by DC memory fetch blocks. It provides a small vtable for setting page-table base and page-table depth per VMID instance.

## Important APIs/Data Structures
`struct vmid` stores a `vmid_funcs` pointer, context, and instance id. `vmid_funcs` provides `set_page_table_base` and `set_page_table_depth`, both operating on a VMID object.

## Control Flow
When virtual memory state is programmed for scanout, callers select a VMID and write page-table base/depth through this vtable. The header itself contains no policy for allocation or use counting.

## Dependencies
It includes `dc_types.h`, mainly for `dc_context` and physical address types.

## Integration Points
VMID programming works with `mem_input.h` VM context setup and `vm_helper.h` usage tracking. Resource or VM helper code decides which VMID is used by HUBP instances, while ASIC code implements these writes.

## Risks
Wrong page-table base/depth can cause GPU page faults or display fetch failures. The interface is minimal, so callers must validate VMID availability and address ranges elsewhere.

## Test/Build Signals
Build signals are VMID implementation vtable compatibility. Runtime signals include fault-free scanout for VM-backed surfaces and correct behavior across VMID reuse.
