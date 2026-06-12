# Research: sources/linux/security/apparmor/label.c

## Purpose
This file implements AppArmor label lifecycle, canonicalization, replacement, merging, lookup, and destruction. Labels are sorted profile vectors stored in namespace labelsets and redirected through proxies when policy is replaced.

## Important APIs/data structures
Important internal helpers include `profile_cmp()`, `vec_cmp()`, `aa_vec_unique()`, `aa_label_init()`, `aa_label_alloc()`, `__label_insert()`, `__label_replace()`, `__label_remove()`, `vec_find()`, `vec_create_and_insert_label()`, `label_merge_insert()`, and `aa_label_merge()`. `aa_proxy` objects hold RCU label redirection and are kref-managed. Labelsets use rbtrees ordered by namespace/profile hierarchical names.

## Control flow
Allocation creates a label, assigns a secid, initializes refcounts and proxy state, and null-terminates the vector. Insert/find flow sorts and uniques profile vectors, searches the namespace labelset rbtree, and either returns an existing equivalent label or inserts a new one with an extra reference. Replacement marks the old label stale, redirects its proxy, and either replaces its rbtree node or removes/reinserts across namespaces. Destruction removes tree membership if needed, drops profile/string/proxy/secid references, and frees by RCU callback when the label had a live namespace.

## Dependencies
It includes Linux audit, seq_file, and sort helpers plus AppArmor core, credential, label, policy, and secid headers. It relies on namespace locks, label flags, profile refcount helpers, RCU, rbtrees, and secid allocation.

## Integration points
`cred.h` and `lsm.c` rely on stale-label resolution implemented here. `policy_ns.h` supplies namespace labelsets. `secid.h` supplies label secid allocation/free. `perms.h` label iteration and cross-check macros depend on canonical vector ordering maintained by this file.

## Risks
Reference ownership is complex: labelsets do not hold refs, profiles do, proxies redirect stale labels, and RCU delays freeing. Incorrect sorting or duplicate removal breaks canonical identity and subset/merge checks. Replacement across namespaces requires lock handoff to the destination labelset. Failing to share or redirect proxies correctly can leave credentials pointing at stale policy.

## Test/build signals
Runtime signals include stable reuse of equivalent compound labels, correct label replacement after profile reload, correct subset and merge results, no secid leaks, and no RCU/refcount warnings under concurrent task/file/socket mediation. Build signals include all label helper declarations resolving for credential, task, and LSM users.
