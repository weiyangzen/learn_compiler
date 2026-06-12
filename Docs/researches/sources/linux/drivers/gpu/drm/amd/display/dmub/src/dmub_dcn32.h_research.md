# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.h

## Purpose
Defines the DCN32 DMUB register list, field list, register metadata structs, and hardware function prototypes. It extends the DCN31 surface with region6, additional scratch registers, GPINT_DATAIN0, TMR AXI space configuration, and SubVP/system-memory support.

## Important APIs/Data Structures
`DMUB_DCN32_REGS()` lists the DCN32 DMCUB registers, while `DMUB_DCN32_FIELDS()` lists bitfields used by register helpers. `struct dmub_srv_dcn32_reg_offset`, `struct dmub_srv_dcn32_reg_mask`, `struct dmub_srv_dcn32_reg_shift`, and `struct dmub_srv_dcn32_regs` store runtime-populated metadata. Prototypes cover reset, firmware load, ZFB load, windows, mailboxes, GPINT, boot options, outbox0, diagnostics, inbox0 ack/cmd, system-memory configuration, SubVP surface save, and register initialization.

## Control Flow
The header has no executable flow. Its macros expand in `dmub_dcn32.c`, and its function declarations are wired into `dmub_srv_hw_setup()` for DCN32-class ASICs.

## Dependencies
Includes `dmub_dcn31.h`, inheriting shared DMUB types and common DCN31 declarations. It also references `struct dc_context` and `struct dc_plane_address` through broader display-core includes in implementation units.

## Integration Points
`dmub_srv.c` uses this header to install DCN32 callbacks and to keep static `dmub_srv_dcn32_regs` storage. The generated register table is consumed by `dmub_reg.h` macros through `dmub->regs_dcn32`.

## Risks
The field and register lists must align exactly with generated DCN32 register headers and the operations in `dmub_dcn32.c`. Missing fields can break system-memory firmware placement, GPINT interrupt handling, or SubVP scratch state.

## Test/Build Signals
Build failures indicate missing generated register/field names or signature drift. Runtime signals include successful DCN32/321 service setup, firmware boot, inbox/outbox traffic, system-memory firmware mode, and diagnostic extraction.
