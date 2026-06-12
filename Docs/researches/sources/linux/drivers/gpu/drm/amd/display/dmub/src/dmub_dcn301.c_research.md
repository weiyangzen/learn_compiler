# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c

## Purpose
`dmub_dcn301.c` materializes the common DMUB register table for DCN 3.0.1/Vangogh hardware. It provides register mapping only, with no new runtime hardware functions in this file.

## Important APIs/Data Structures
The exported object is `dmub_srv_dcn301_regs`, a `struct dmub_srv_common_regs` initialized through the common register and field macro lists.

## Control Flow
This file performs compile-time macro expansion only. `DMUB_SR` expands common register names to offsets through `REG_OFFSET`, and `DMUB_SF` expands common fields into masks and shifts through `FD_MASK` and `FD_SHIFT`.

## Dependencies
It includes `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn301.h`, `dcn/dcn_3_0_1_offset.h`, `dcn/dcn_3_0_1_sh_mask.h`, and `vangogh_ip_offset.h`. `BASE_INNER(seg)` uses `DCN_BASE__INST0_SEG##seg`.

## Integration Points
The DMUB service can select `dmub_srv_dcn301_regs` for DCN301 hardware while reusing common DCN20-style functions declared by the inherited header. This table is the hardware address binding for those shared operations.

## Risks
The file assumes DCN301 exposes every register and field in the common macro lists. If a common list changes without matching DCN301 register definitions, build failures or incorrect register access can result.

## Test/Build Signals
Build success confirms all macro-expanded offsets, masks, and shifts exist in the DCN 3.0.1 headers. Runtime validation is indirect through successful DMUB reset, load, mailbox, and GPINT operations on DCN301 hardware.
