# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.c

## Purpose
Creates auxiliary flow tables that redirect TTC UDP or ANY traffic types through match-specific tables before falling back to TTC default destinations.

## Important APIs/Data Structures
- `struct mlx5e_fs_udp` stores IPv4/IPv6 UDP tables, default rules, and refcount.
- `struct mlx5e_fs_any` stores an ANY ethertype table, default rule, and refcount.
- Public APIs create/destroy redirect tables and add/delete per-TIR redirect rules.

## Control Flow
UDP create allocates state, creates IPv4 and IPv6 tables with match and default groups, installs default rules to original TTC destinations, and redirects TTC UDP entries to the new tables. ANY create performs the same pattern for `MLX5_TT_ANY`. Destroy decrements refcount, restores TTC default destinations, removes default rules/tables, and clears flow-steering pointers.

## Dependencies
Depends on mlx5 flow table/rule APIs, TTC helpers, flow steering getters/setters, and firmware match field macros.

## Integration Points
Used by mlx5e features that need traffic-type-specific redirection to a selected TIR by UDP destination port or EtherType.

## Risks
Refcounts must match create/destroy users or TTC destinations can remain redirected. Error unwind destroys only created tables, so table index handling is critical. The ANY table creation uses UDP table sizing constants, which is intentional-looking but worth preserving carefully during edits.

## Test/Build Signals
Build with mlx5e flow steering. Runtime signals include successful TTC destination changes, matching rules forwarding to requested TIRs, default traffic falling back correctly, and restoration after final destroy.
