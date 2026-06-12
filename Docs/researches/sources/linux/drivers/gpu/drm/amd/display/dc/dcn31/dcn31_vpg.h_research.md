# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.h

## Purpose
This header defines the DCN31 VPG register wrapper, extending the DCN3 generic packet register surface with memory-power fields.

## Important APIs/Data Structures
`VPG_DCN31_REG_LIST` lists the generic packet registers plus `VPG_MEM_PWR`. `struct dcn31_vpg_registers` mirrors that list. `VPG_DCN31_REG_FIELD_LIST` includes generic packet conflict, data, immediate update, frame update, and memory-power fields. `struct dcn31_vpg` embeds `struct vpg base`.

## Control Flow
There is no runtime control flow. Macro expansion supplies generated register/field metadata used by construction and register helpers.

## Dependencies
The header includes `vpg.h` and depends on generated register macros `SRI` and `SE_SF`.

## Integration Points
DCN31 resource code uses the register and mask/shift macros to create per-instance VPG tables. The declared `vpg31_construct`, `vpg31_poweron`, and `vpg31_powerdown` functions populate the generic VPG interface.

## Risks
The packet fields duplicate DCN30 field coverage and must stay compatible with the shared `vpg3_update_generic_info_packet` implementation. Missing or incorrect memory-power fields would only appear when low-power callbacks are exercised.

## Test/Build Signals
Compile checks should catch missing register names and field macros. Runtime signals include packet-slot programming for indexes 0 through 14 and correct light-sleep force/disable behavior.
