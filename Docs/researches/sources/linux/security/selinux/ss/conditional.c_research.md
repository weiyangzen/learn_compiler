# Research: sources/linux/security/selinux/ss/conditional.c

## Purpose

This file implements SELinux conditional policy support. It reads/writes booleans and conditional rule blocks, evaluates reverse-polish boolean expressions, enables/disables conditional avtab entries, computes conditional access additions, and duplicates conditional policy state for policy reload/conversion.

## Important APIs/Data Structures

- `cond_policydb_init()`, `cond_policydb_destroy()`, `cond_policydb_dup()`, and `cond_policydb_destroy_dup()` manage conditional state.
- `cond_read_bool()`, `cond_index_bool()`, and `cond_init_bool_indexes()` load and index booleans.
- `cond_read_list()` and `cond_write_list()` serialize conditional nodes and their true/false rule lists.
- `evaluate_cond_nodes()` updates `AVTAB_ENABLED` bits based on current boolean values.
- `cond_compute_av()` and `cond_compute_xperms()` merge enabled conditional rules into access decisions.

## Control Flow

Boolean expressions are evaluated as reverse-polish notation using a bounded stack. A conditional node toggles rules in its true and false lists when the expression state changes; undefined expressions disable all rules for that node. During policy load, conditional AV lists are parsed via `avtab_read_item()` into `te_cond_avtab`, with conflict checks for type rules against unconditional and other conditional rules. At decision time, conditional avtab searches iterate matching enabled nodes and OR or AND decision fields according to rule kind.

## Dependencies

The file depends on avtab operations, policydb/symtab structures, security-server services for xperm merging, binary policy read/write helpers, and kernel memory allocation.

## Integration Points

Policy loading calls the read/index/evaluate paths. selinuxfs boolean files eventually update policy boolean states and trigger reevaluation. Access decision computation calls `cond_compute_av()` and `cond_compute_xperms()` after base avtab decisions.

## Risks

Expression depth is capped by `COND_EXPR_MAXDEPTH`; malformed expressions become undefined and disable rules. Conditional type rules have special conflict rules because multiple active type transitions could be ambiguous. Duplicate policy-state paths share boolean keys but duplicate datums, so cleanup callbacks must not free shared keys.

## Test/Build Signals

Policy tests should cover boolean parsing, invalid boolean states, expression operators, undefined/overdeep expressions, true/false rule toggling, conditional type-rule conflicts, conditional xperms version support, and boolean commit behavior through selinuxfs.
