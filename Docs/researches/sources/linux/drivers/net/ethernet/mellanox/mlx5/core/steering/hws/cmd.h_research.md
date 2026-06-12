# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.h

## Purpose
`cmd.h` declares the HWS firmware command wrapper interface and the attribute structures used to create, modify, query, and destroy flow steering hardware objects.

## Important APIs and Data Structures
- Flow table attributes cover create, modify, query, forward-table helper creation, and FTE destination/action programming.
- `struct mlx5hws_cmd_rtc_create_attr` describes RTC creation, including PD, STC/STE bases, miss FT, update/access modes, hash definers, size/depth, table type, reparse mode, jumbo/range flags, and definers.
- `struct mlx5hws_cmd_stc_modify_attr` is a large union describing STC actions: counters, TIR/FT/vport jumps, modify/header insert/remove, ASO, STE table jump, remove words, crypto, trailer, and inline action data.
- `struct mlx5hws_cmd_query_caps` stores all HWS-relevant device capabilities consumed by context, definer, BWC, and command code.
- Public functions wrap flow table, RTC, STC, STE, definer, argument, header modify pattern, packet reformat, SQ ready, WQE generation, capability query, miss-table connection, and GVMI query commands.

## Control Flow
Callers populate an attribute structure, pass it to a command helper, and receive an object ID or error. Destroy helpers accept object IDs. Capability query fills a persistent context caps object used by later setup and feature checks.

## Dependencies
The header depends on mlx5 core device types, firmware enum values, HWS context/table type enums, pool chunks, and packet/action constants supplied by the surrounding include stack.

## Integration Points
Context open calls capability query. Context, pool, action, matcher, definer, BWC complex, debug, and packet reformat paths all rely on command wrappers. `mlx5hws_cmd_set_attr_connect_miss_tbl()` connects table miss behavior to the context default miss resource for FDB flows.

## Risks
- Attribute structs mirror firmware command layouts; enum or field mismatch causes invalid hardware objects.
- Many fields are table-type-specific or action-type-specific but live in shared structures.
- Capability fields gate behavior elsewhere; missing initialization can make later checks misleading.
- `WIRE_PORT` and `ACCESS_KEY_LEN` are command ABI constants.

## Test/Build Signals
Compile coverage checks all command attribute uses. Runtime signals include successful context capability discovery, flow table/RTC/STC/STE/definer lifecycle, packet reformat creation/destruction, generated WQE status success, and correct FDB miss-table connection.
