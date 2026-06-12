# Research: sources/linux/security/apparmor/lib.c

## Purpose
This file implements shared AppArmor utilities for debug parameter handling, string tables, counted strings, permission auditing, permission-mode application, label matching, final permission checks, and common policy-name lifecycle.

## Important APIs/data structures
Global permission sets include `nullperms` and `allperms`. `debug_values_table` maps sysfs/debug parameter strings to debug bitmasks. String-table functions manage `aa_str_table`. Permission helpers include `aa_perm_mask_to_str()`, `aa_audit_perm_names()`, `aa_audit_perm_mask()`, `aa_apply_modes_to_perms()`, `aa_profile_match_label()`, and `aa_check_perms()`. Policy helpers `aa_policy_init()` and `aa_policy_destroy()` manage `struct aa_policy` names and lists.

## Control flow
Debug parsing splits a comma/newline-separated string and ORs known debug values. String-table resize allocates a new table, transfers common entries, frees truncated strings, and clears new slots. Permission checking computes denied bits as requested bits outside allow or inside deny, selects audit type based on kill/complain/deny/audit masks, applies quiet/hide handling, emits audit data when needed, and returns either success or an errno. Policy initialization allocates a counted hierarchical name, derives `base.name` from it, and initializes list heads.

## Dependencies
It includes Linux ctype, mm, slab, string, and vmalloc headers plus AppArmor audit, core, lib, perms, and policy headers. It depends on global mode/audit variables and audit infrastructure.

## Integration points
All mediation classes feed computed `aa_perms` into `aa_check_perms()`. `lsm.c` exposes debug parameters using `aa_parse_debug_params()` and `aa_print_debug_params()`. `policy.h` profiles and namespaces use `aa_policy_init()`/`aa_policy_destroy()` through their common base.

## Risks
Permission-mask logic is central security behavior; small changes can convert denials into complain-mode allows, hide `ENOENT`, suppress audits, or kill tasks. String-table resizing frees sensitive data and must preserve entries correctly. `basename()` treats `//` as profile hierarchy separators, so hierarchical names must be well formed.

## Test/build signals
Runtime signals include correct sysfs debug parameter parsing/printing, audit mask formatting, enforce/complain/kill/user mode behavior, hidden denials returning `-ENOENT`, and clean policy-name refcounting. Build signals include all class-specific mediation code linking against shared permission helpers.
