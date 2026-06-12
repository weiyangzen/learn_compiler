# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c

## Purpose
Instantiates the DCN 3.1.5 DMUB register table while reusing the common DCN31 hardware implementation. Its primary role is to bind DCN315 generated register offsets and field masks into `struct dmub_srv_dcn31_regs`.

## Important APIs/Data Structures
The exported object is `dmub_srv_dcn315_regs`. It uses `DMUB_DCN31_REGS()` for offsets and `DMUB_DCN315_FIELDS()` for masks/shifts, which is the key variant difference from the base DCN31 table.

## Control Flow
There is no runtime algorithm beyond static table construction. `dmub_srv_hw_setup()` chooses `dmub_srv_dcn315_regs` for `DMUB_ASIC_DCN315`, and subsequent common DCN31 operations issue register reads/writes through that table.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn315.h`, and generated `dcn_3_1_5_offset.h` / `dcn_3_1_5_sh_mask.h`. Fixed `DCN_BASE__INST0_SEG*` constants provide segment bases for `REG_OFFSET_EXP`.

## Integration Points
The table is consumed via `dmub->regs_dcn31` by shared DCN31 functions. It is part of the service dispatch path for DCN315 firmware loading, windows, mailboxes, GPINT, and diagnostics.

## Risks
DCN315 uses `DMUB_DCN315_FIELDS()` rather than `DMUB_DCN31_FIELDS()`, including GPINT2 interrupt field names. Any mismatch between field macro set and common DCN31 code can break GPINT dataout acknowledgement or interrupt handling.

## Test/Build Signals
Compilation checks that every DCN315 field macro exists. Runtime signals include successful DMUB init, inbox/outbox operation, and GPINT interrupt acknowledgement on DCN315 silicon.
