# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_acl.c

## Purpose
`prestera_acl.c` implements Prestera ACL state management and hardware offload plumbing. It manages rulesets, rules, rule entries, vTCAM IDs, action construction, counter/policer resources, block binding, priority tracking, and hardware rule add/delete.

## Important APIs/Data Structures
Important exported functions include `prestera_acl_init()`, `prestera_acl_fini()`, ruleset get/lookup/offload/bind/unbind/put helpers, rule create/add/delete/destroy/stats helpers, rule-entry create/find/destroy helpers, `prestera_acl_vtcam_id_get()`, `prestera_acl_vtcam_id_put()`, and `prestera_acl_chain_to_client()`. Key private structures are `prestera_acl`, `prestera_acl_ruleset`, `prestera_acl_rule_entry`, `prestera_acl_ruleset_ht_key`, and `prestera_acl_vtcam`.

## Control Flow
Initialization allocates `prestera_acl`, initializes rule-entry and ruleset rhashtables, UID IDR, and vTCAM/rule lists, then stores it in `sw->acl`. A ruleset is created or looked up per flow block and chain, assigned a PCL ID from UID plus chain, optionally offloaded to a vTCAM, and bound to ports or index interfaces. Rule add inserts the rule into the ruleset hash, injects PCL ID into its keymask, creates a hardware rule entry with actions, binds chain-zero blocks on first rule, tracks priority, and increments rule count. Delete reverses hash/list/hardware entry state and unbinds blocks when the last chain-zero rule disappears.

## Dependencies
The file depends on rhashtable, IDR, Prestera flow block types, hardware vTCAM/policer APIs, counter APIs, and shared Prestera switch/port structures. It uses key/action definitions from `prestera_acl.h`.

## Integration Points
Flower and flow code build `prestera_acl_rule` and `prestera_acl_rule_entry_arg` objects, then call into this file for offload. Counters are allocated through `prestera_counter_get()` and reported through `prestera_counter_stats_get()`. Policer actions map to Prestera hardware policer create/set/release calls. vTCAM interface binding links rulesets to ports or jump targets.

## Risks
Reference counts must balance across rulesets, jump rulesets, vTCAMs, and counter blocks. Error paths around hardware rule add, block bind, action construction, and hash insertion must unwind in the right order. vTCAM keymask fallback can fit a rule into an existing broader vTCAM, which requires precise keymask compatibility. Duplicate rule-entry keys are rejected to avoid shared hardware state ambiguity.

## Test/Build Signals
Build signals include rhashtable, IDR, hardware ACL, policer, and counter symbols resolving. Runtime signals include successful ACL init/fini without WARNs, ruleset reuse/refcounting, vTCAM creation/destruction, port bind/unbind, flower add/delete/stats, counter increments, policer creation, and clean behavior when unsupported chains or duplicate cookies are requested.
