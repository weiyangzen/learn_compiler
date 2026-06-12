# Research: sources/linux/security/apparmor/include/label.h

## Purpose
This header defines AppArmor labels, label sets, proxy redirection, label iteration, and refcount helper contracts. Labels are the core confinement identity: a task, file, socket, or profile can be confined by one or more profiles represented as a canonical sorted vector.

## Important APIs/data structures
`struct aa_label` contains a common refcount, rbtree node, RCU callback, replacement proxy, hierarchical name, flags, secid, profile vector size, mediation bitmask, and either embedded profile/rules pointers or a flexible vector of profiles. `struct aa_labelset` stores labels in a namespace-local rbtree under an rwlock. `struct aa_proxy` redirects stale labels to replacements. `enum label_flags` records profile/unconfined/stale/debug/tree/namespace properties. Iteration macros such as `label_for_each`, `label_for_each_confined`, `label_for_each_in_merge`, and `fn_for_each` drive mediation across compound labels.

## Control flow
Callers sort and unique profile vectors, then find or create canonical labels through `aa_vec_find_or_create_label()`. Iteration helpers walk all profiles, confined profiles, namespace-filtered profiles, or merge differences. Stale detection routes callers to newest labels through proxy-aware helpers declared later in the header.

## Dependencies
It depends on Linux kref, audit, rbtree, RCU, AppArmor core definitions, and `lib.h`. It forward-declares policy namespace and ruleset structures to avoid a full include cycle.

## Integration points
`label.c` implements the label lifecycle and rbtree logic declared here. `cred.h`, `task.h`, `file.h`, `net.h`, `policy.h`, `secid.h`, and `lsm.c` use labels as the common subject/object identity. Permission macros in `perms.h` depend on label iteration helpers for cross-label checks.

## Risks
Label vectors must stay sorted, unique, null-terminated, and reference-counted; violations can corrupt comparison, matching, and cleanup. Stale label proxy handling is subtle under RCU and namespace locks. The flexible union has different layout meanings for profile labels versus compound labels, so `FLAG_PROFILE` must be correct.

## Test/build signals
Build signals are compilation of all label consumers. Runtime signals include stable compound-label reuse, correct profile replacement redirection, correct secid allocation/free, and no RCU/refcount warnings under policy replacement and task/file/socket label churn.
