# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.c

## Purpose
This file implements the DCN 3.0 video packet generator operation used to program generic info packets into VPG GSP memory. It also constructs a `dcn30_vpg` instance and connects it to the generic `struct vpg` function table.

## Important APIs/Data Structures
The main API is `vpg3_update_generic_info_packet`, exposed through `struct vpg_funcs.update_generic_info_packet`. `vpg3_construct` initializes `struct dcn30_vpg` with context, instance id, register table, shift table, mask table, and function table. The code consumes `struct dc_info_packet` header bytes `hb0` through `hb3` and sideband payload `sb`.

## Control Flow
Packet update validates the packet index range, waits for `VPG_GENERIC_CONFLICT_OCCURED` to clear, clears the conflict flag, selects a data index using `packet_index * 9`, writes one header dword and eight payload dwords, then triggers either the immediate update bit or the frame update bit corresponding to packet indexes 0 through 14. Construction is direct field assignment.

## Dependencies
The implementation depends on `dcn30_vpg.h`, `dc_bios_types.h`, and `reg_helper.h`. Register access is entirely through `REG_WAIT`, `REG_UPDATE`, `REG_SET_4`, and `REG_WRITE` macros backed by the register/shift/mask tables.

## Integration Points
Higher display code calls this through the generic VPG interface. DCN31 VPG reuses `vpg3_update_generic_info_packet`, so this implementation is shared by later DCN generations with compatible generic packet programming.

## Risks
Invalid packet indexes only assert and then fall through to default switch behavior, so non-debug builds may silently do little after selecting an out-of-range data offset. The payload is cast to `uint32_t *`, relying on the expected layout and alignment of `dc_info_packet.sb`. Polling has a fixed retry budget of 50.

## Test/Build Signals
Compile coverage requires the DCN30 VPG object and generated register fields to agree with `dcn30_vpg.h`. Runtime validation is hardware-oriented: successful packet transmission, absence of conflict timeout warnings, and correct immediate/frame update behavior per packet index.
