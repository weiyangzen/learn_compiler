# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.c

## Purpose
This file defines the DCN31 VPG wrapper. It reuses DCN30 generic info-packet programming and adds VPG memory low-power control.

## Important APIs/Data Structures
`vpg31_construct` initializes `struct dcn31_vpg`. `vpg31_poweron` and `vpg31_powerdown` are added to the `struct vpg_funcs` table alongside `vpg3_update_generic_info_packet`.

## Control Flow
Powerdown checks `dc->debug.enable_mem_low_power.bits.vpg`; if disabled, it returns. Otherwise, it clears light-sleep disable and forces GSP light sleep. Poweron reads `VPG_GSP_MEM_PWR_STATE`; if the debug bit is false and the state is already zero, it returns. Otherwise, it disables light sleep and clears the force bit. Construction performs direct assignment of base and register metadata.

## Dependencies
The file includes `dcn30/dcn30_vpg.h` for the shared update function, `dcn31_vpg.h` for the concrete type, `reg_helper.h`, and `dc/dc.h` for debug fields.

## Integration Points
DCN31 resource code constructs this object and uses it through the generic VPG interface. Packet update behavior remains compatible with DCN30, while memory-power callbacks are available to power-management code.

## Risks
The poweron condition depends on both debug configuration and current memory state; incorrect state reads can skip a needed wake. The generic packet writer assumes DCN31 register layout remains compatible with DCN30 plus the extra memory-power register.

## Test/Build Signals
Build requires the DCN31 VPG register field list and the DCN30 packet update symbol. Runtime signals include successful generic packet transmission and correct VPG memory state changes under the low-power debug setting.
