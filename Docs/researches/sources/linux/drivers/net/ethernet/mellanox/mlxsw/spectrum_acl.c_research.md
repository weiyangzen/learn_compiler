# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl.c

## Purpose
This file is the generic Spectrum ACL manager. It owns the ACL subsystem object, rule/ruleset lookup tables, rule lifecycle, action construction helpers, activity polling, statistics collection, dummy FID access, and dispatch from higher-level ACL users into hardware-specific TCAM profile operations.

## Important APIs/Data Structures
`struct mlxsw_sp_acl` owns the AFK encoder, dummy FID, ruleset hash table, global rule list, activity delayed work, and embedded `struct mlxsw_sp_acl_tcam`. `struct mlxsw_sp_acl_ruleset` is keyed by flow block, chain index, and profile ops; it contains a per-ruleset rule hash table, priority range, refcount, and profile-private tail storage. `struct mlxsw_sp_acl_rule` stores a cookie, rule info, last stats, list linkage, and profile-private tail storage.

Important public APIs include `mlxsw_sp_acl_ruleset_get`, `mlxsw_sp_acl_ruleset_put`, `mlxsw_sp_acl_rule_create`, `mlxsw_sp_acl_rule_add`, `mlxsw_sp_acl_rule_del`, `mlxsw_sp_acl_rule_action_replace`, `mlxsw_sp_acl_rule_lookup`, `mlxsw_sp_acl_rule_get_stats`, `mlxsw_sp_acl_init`, and `mlxsw_sp_acl_fini`. The rule-info helpers append actions such as drop, trap, forward, mirror, VLAN modify, priority, mangle, police, count, FID set, ignore, and sample.

## Control Flow
ACL initialization allocates the ACL object plus TCAM private space, creates the AFK encoder using hardware resources and `mlxsw_sp->afk_ops`, initializes the ruleset hash table, gets a dummy FID, initializes the TCAM subsystem, and starts delayed activity polling.

Ruleset get either reuses an existing ruleset by hash key or creates one by initializing its rule hash, calling profile `ruleset_add`, and inserting it into the ACL ruleset table. Rule creation bumps the ruleset refcount, allocates private profile storage, and allocates or adopts an AFA action block. Rule add calls the profile `rule_add`, inserts the rule into the ruleset hash, binds chain-zero singular rulesets to all flow-block bindings, adds the rule to the global activity list, and updates flow-block counters. Deletion reverses those steps.

Action helpers append encoded actions to `rulei->act_block`; mangle support is table-driven and dispatches through Spectrum-1 or Spectrum-2 rule-info ops. Activity work periodically walks all rules under `rules_lock`, asks profile ops for hardware activity, and updates `last_used`. Statistics read flow counters and policer drop counters, report deltas since the previous read, and update cached counters.

## Dependencies
This file depends on Linux rhashtable, list, mutex, refcount, netdevice, TC VLAN/action definitions, Spectrum core/resources/FID/flow-block facilities, AFK/AFA core helpers, policer/counter/port-range helpers, and the TCAM profile interface declared in `spectrum_acl_tcam.h`.

## Integration Points
Flower, multicast routing, and other ACL users call into this layer to create rulesets and rules. Hardware-specific behavior is delegated through `struct mlxsw_sp_acl_profile_ops` from `spectrum_acl_tcam.c`. Action construction integrates with `core_acl_flex_actions`, span/mirror, policer, flow counter, psample, FID, and port range subsystems.

## Risks
Ruleset binding rollback must preserve flow-block binding consistency. Singular ruleset logic assumes the ACL subsystem keeps its own reference plus at most one rule reference when deciding whether to bind or unbind chain-zero rulesets. IPv6 mangle action ordering is stateful and rejects unsupported field sequences. Stats are delta-based, so callers expecting absolute counters must account for cached `last_*` updates. Cleanup warns if rules remain, indicating leaked rules or incorrect teardown order.

## Test/Build Signals
Build signals include successful linkage against AFK/AFA, TCAM, counter, policer, FID, and flow-block APIs. Runtime signals include successful ACL init/fini, TC flower offload add/delete paths, correct netlink extack errors for unsupported actions, non-leaking rule/ruleset refcounts, periodic activity updates without device errors, and stats deltas matching hardware counters.
