# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.h

## Purpose
Declares mlx5e traffic-type redirect APIs for UDP and ANY flow-steering tables.

## Important APIs/Data Structures
- `mlx5e_fs_tt_redirect_udp_create()` / `_destroy()` manage UDP redirect table lifetime.
- `mlx5e_fs_tt_redirect_udp_add_rule()` adds UDP destination-port rules to a TIR.
- `mlx5e_fs_tt_redirect_any_create()` / `_destroy()` manage ANY redirect table lifetime.
- `mlx5e_fs_tt_redirect_any_add_rule()` adds EtherType rules to a TIR.
- `mlx5e_fs_tt_redirect_del_rule()` removes rules created by either path.

## Control Flow
No local runtime flow. Callers create the relevant redirect table set, add rules, delete rules, and destroy the table set when no longer needed.

## Dependencies
Depends on `en/fs.h`, mlx5 flow handles, traffic type enums, and TIR numbers.

## Integration Points
Included by feature modules that need to steer selected UDP or EtherType traffic away from the default TTC destination.

## Risks
Rules are valid only while the corresponding redirect table exists. Callers must pair adds with `mlx5e_fs_tt_redirect_del_rule()` and respect create/destroy refcounting in the implementation.

## Test/Build Signals
Compile catches prototype drift. Runtime validation is correct rule installation and cleanup through `fs_tt_redirect.c`.
