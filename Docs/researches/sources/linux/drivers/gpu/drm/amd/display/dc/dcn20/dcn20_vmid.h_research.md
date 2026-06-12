# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.h

## Purpose
This header defines the DCN2 VMID register descriptors, mask/shift structures, VMID wrapper, and setup API.

## Important APIs/Data Structures
Macros `DCN20_VMID_REG_LIST`, `DCN20_VMID_MASK_SH_LIST`, and `DCN20_VMID_REG_FIELD_LIST` describe VM context registers and fields. Structures are `dcn20_vmid_shift`, `dcn20_vmid_mask`, and `dcn20_vmid`, which stores context plus register, shift, and mask tables. The declared API is `dcn20_vmid_setup()`.

## Control Flow
The header has no executable flow. Resource code expands the macro lists for concrete VM context instances and later passes the wrapper to setup.

## Dependencies
It includes `vmid.h` for generic VMID page-table configuration types and relies on ASIC register symbols where macros are expanded.

## Integration Points
The header connects display memory-management code with generation-specific VM context registers. `dcn20_vmid.c` uses the fields to program page table bounds and base.

## Risks
Register field names all use context 0 naming in masks while the register list is instance-indexed. This is normal for AMD register headers but sensitive to macro misuse.

## Test/Build Signals
Successful table expansion and `dcn20_vmid.c` compilation are the build signals. Runtime validation is no VMID-ready timeout and correct page-table translation for display surfaces.
