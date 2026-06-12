# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.c

## Purpose
Implements the DCN2.0 hubbub backend. It extends the DCN1 base with VMID/page-table setup, DCN VM aperture programming, DCHUB reference frequency readback, enhanced DCC support, state readback, and DCN2-specific watermark thresholds.

## Important APIs and Data Structures
- `hubbub2_dcc_support_swizzle()` and `hubbub2_dcc_support_pixel_format()` add render swizzle and additional RGB formats.
- `hubbub2_get_dcc_compression_cap()` computes DCC caps using the configured detile buffer size and const-color support.
- `hubbub2_init_dchub_sys_ctx()` programs system aperture and protection fault default page address, and initializes VMID 0 when GART is active.
- `hubbub2_init_vm_ctx()` maps virtual address configuration into VMID page-table setup.
- `hubbub2_update_dchub()` programs DCN VM FB/AGP aperture registers.
- `hubbub2_read_state()` captures VM fault, debug, watermark, and DRAM state registers.

## Control Flow
DCC capability follows the DCN1 decision tree with detile buffer size taken from `struct dcn20_hubbub`. Page-table depth/block-size helpers translate software values into hardware enums with assertions on unsupported values. Watermark programming reuses DCN1 urgent/stutter/pstate helpers, with a special safe-to-lower override when pstate support transitions from supported to unsupported.

## Dependencies
The file depends on `dcn20_hubbub.h`, `reg_helper.h`, and `clk_mgr.h`. It uses `dcn20_vmid_setup()`, clock-manager pstate support flags, DCN VM fault registers, and Display Core DCC/watermark data structures.

## Integration Points
DCN2 resource construction calls `hubbub2_construct()`. GPUVM initialization paths use VMID and aperture functions. Bandwidth code uses the function table for watermarks and DCC caps, while diagnostics use state readback.

## Risks
`hubbub2_read_state()` appears to store `DCN_VM_FAULT_ADDR_LSB` into `vm_fault_addr_msb`, which may be a bug or typo. Unsupported page-table values assert but continue with defaults in the block-size case. DCC support depends on detile buffer sizing initialized by the constructor.

## Test and Build Signals
Runtime signals include successful VMID setup, correct VM fault reporting, stable DCHUB ref frequency near 50 MHz when timer is enabled, DCC caps matching DCN2 hardware, and watermark behavior during pstate support transitions.
