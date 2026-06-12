# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/vm_helper.h

## Purpose
`vm_helper.h` declares a lightweight VMID usage tracker for HUBP instances. It helps record which VMIDs are used by which HUBPs.

## Important APIs/Data Structures
`MAX_HUBP` is 6. `vmid_usage` stores two integer usage slots. `vm_helper` stores the number of VMIDs and a `hubp_vmid_usage` array indexed by HUBP. The API provides `vm_helper_mark_vmid_used` and `vm_helper_init`.

## Control Flow
Initialization sets up the helper for the available VMID count. As pipe/HUBP programming assigns VMIDs, callers mark usage for a position and HUBP index.

## Dependencies
It includes `dc_types.h` for common DC integer and context-related types.

## Integration Points
This helper complements `vmid.h` hardware programming and `mem_input.h` VM context setup. It is used by resource or plane programming logic that needs to track VMID/HUBP relationships.

## Risks
The fixed `MAX_HUBP` must match supported hardware assumptions in the surrounding code. Bounds checking is not visible in the header, so callers must pass valid VMID positions and HUBP indexes.

## Test/Build Signals
Build signals include implementation and caller prototype compatibility. Runtime signals include correct VMID reuse/accounting and absence of VM faults during multi-plane scanout.
