# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_vmid.c

## Purpose
This file programs DCN2 VMID page-table context registers for GPU virtual memory access by display hardware.

## Important APIs/Data Structures
The public API is `dcn20_vmid_setup(struct dcn20_vmid *vmid, const struct dcn_vmid_page_table_config *config)`. The local helper `dcn20_wait_for_vmid_ready()` polls the low page-directory register for readiness. The wrapper is `struct dcn20_vmid`.

## Control Flow
Setup writes start logical page address, end logical page address, page table depth and block size, then page table base high bits. It writes `PAGE_TABLE_BASE_ADDR_LO32` last, per hardware requirement, and then polls until bit 0 of the low entry indicates the VM context update is complete.

## Dependencies
The file depends on `linux/delay.h`, `dcn20_vmid.h`, `reg_helper`, DC logging, and `struct dcn_vmid_page_table_config`.

## Integration Points
Display resource or memory-management code calls this when assigning a DCN VM context. The programmed VMID affects display memory fetch/writeback address translation.

## Risks
The readiness poll uses hard-coded `10000 * 5us` retry timing and asserts/logs on timeout. The low base address register must be programmed last; changing order can violate hardware sequencing. Address bit slicing assumes the config fields are page-number style values expected by hardware.

## Test/Build Signals
Build confirms VMID register fields are available. Runtime signals include no timeout warnings, correct display memory access under GPUVM, and valid behavior across different page table depths/block sizes.
