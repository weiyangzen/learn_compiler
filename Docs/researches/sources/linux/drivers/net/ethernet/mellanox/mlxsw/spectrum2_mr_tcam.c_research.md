# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum2_mr_tcam.c

## Purpose
This file implements the Spectrum-2 multicast-router TCAM backend by expressing multicast route lookups as ACL rules. It creates separate ACL rulesets for IPv4 and IPv6 multicast routing, binds their hardware ACL group IDs to the multicast router table, and exposes route create, destroy, and action-update operations through `mlxsw_sp2_mr_tcam_ops`.

## Important APIs/Data Structures
`struct mlxsw_sp2_mr_tcam` owns the `mlxsw_sp` pointer, a private flow block, and the IPv4/IPv6 ACL rulesets. `struct mlxsw_sp2_mr_route` stores the owning TCAM context for later route action replacement. Important helpers include `mlxsw_sp2_mr_tcam_proto_ruleset`, `mlxsw_sp2_mr_tcam_bind_group`, IPv4/IPv6 ruleset init/fini helpers, rule parse helpers, and the route operations in `mlxsw_sp2_mr_tcam_ops`.

IPv4 rules use `MLXSW_AFK_ELEMENT_VIRT_ROUTER`, source IPv4, and group IPv4 elements. IPv6 rules split the virtual router and 128-bit source/group addresses across multiple AFK elements. The exported operation table reports both private object sizes and route callbacks to the multicast router core.

## Control Flow
Initialization creates a flow block, gets an MR-profile ACL ruleset for IPv4, binds its group ID through the `PEMRBT` register, then repeats the process for IPv6. Cleanup unwinds in reverse order.

Route creation selects the ruleset from `key->proto`, creates an ACL rule keyed by `route_priv`, fills `rulei->priority`, encodes VR/source/group key-mask values, and calls `mlxsw_sp_acl_rule_add`. Route destruction looks up the rule by `route_priv`, removes it from hardware, and destroys it. Route update uses the saved `mr_tcam` pointer to look up the rule and replace only the action block.

## Dependencies
The file depends on the generic Spectrum ACL layer for rulesets and rules, AFK element encoding, AFA action blocks, Spectrum multicast route keys and priority types, flow block allocation, and register access through `mlxsw_reg_pemrbt_pack` / `mlxsw_reg_write`.

## Integration Points
`mlxsw_sp2_mr_tcam_ops` is consumed by the multicast router implementation for Spectrum-2-class hardware. The ACL TCAM profile used here is `MLXSW_SP_ACL_PROFILE_MR`, implemented in `spectrum_acl_tcam.c`. Group binding through `PEMRBT` is what connects the ACL group ID to IPv4 or IPv6 multicast router lookups.

## Risks
Protocol dispatch uses `WARN_ON` and `-EINVAL` for unsupported keys, so callers must only pass IPv4 or IPv6. IPv6 address chunk ordering must match AFK encoding expectations. Route cookies are derived from `route_priv`, so lifetime and uniqueness of route private storage matter. Group binding must happen before routes are inserted, otherwise multicast router lookups can miss the ACL group.

## Test/Build Signals
Build coverage requires this file to compile with `spectrum_mr.h`, `spectrum.h`, and ACL/AFA declarations in sync. Runtime signals include successful IPv4 and IPv6 ruleset creation, successful `PEMRBT` writes, correct insertion/deletion of multicast routes, and successful route action replacement without rule recreation.
