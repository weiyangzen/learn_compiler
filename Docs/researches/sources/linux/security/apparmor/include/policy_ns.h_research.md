# Research: sources/linux/security/apparmor/include/policy_ns.h

## Purpose
This header defines AppArmor policy namespaces, namespace accounting, namespace lookup/creation/removal APIs, and namespace reference helpers. Namespaces isolate sets of profiles and labels.

## Important APIs/data structures
`MAX_NS_DEPTH` matches user namespace nesting depth. `struct aa_ns_acct` tracks profile size/count limits and current usage. `struct aa_ns` embeds common policy data, parent link, mutex, accounting, unconfined profile, child namespace list, unique counters, level, revision, wait queue, labelset, raw-data list, and apparmorfs dentries. `ns_unconfined()` returns the namespace's unconfined label.

## Control flow
Namespace lookup functions search visible namespace trees by hierarchical names. Creation functions find or create child namespaces, initialize apparmorfs directories, and update revision/accounting. Removal tears down namespace policy. `aa_get_ns()` and `aa_put_ns()` hold a namespace indirectly through its unconfined profile reference.

## Dependencies
It includes Linux kref plus AppArmor core, apparmorfs, label, and policy headers. It relies on namespace visibility helpers declared in `lib.h`/implemented elsewhere.

## Integration points
`cred.h` derives the current namespace from the current label. `label.c` stores labels in `aa_ns.labels`. `apparmorfs.h` dentry indexes map directly into `aa_ns.dents`. `lsm.c` allocates the root namespace during initialization.

## Risks
Namespace visibility and reference lifetime are subtle because labels, profiles, raw data, and apparmorfs dentries all point back to namespaces. `aa_get_ns()` holding `unconfined` rather than a direct namespace kref is a convention that must remain consistent. Namespace names have character restrictions that lookup paths must enforce.

## Test/build signals
Runtime signals include root namespace allocation, nested namespace creation/removal, revision bumps on policy changes, apparmorfs namespace directory updates, and correct visibility from child and parent namespaces.
