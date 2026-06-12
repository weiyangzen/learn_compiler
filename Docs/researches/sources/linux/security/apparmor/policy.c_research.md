# Research: sources/linux/security/apparmor/policy.c

## Purpose
`policy.c` owns AppArmor profile and policy manipulation: allocation, freeing, lookup, null/learning profile creation, policy administration checks, atomic profile replacement, and profile or namespace removal. It is the central code path for loading, replacing, and tearing down policy objects.

## Important APIs/Data Structures
- `struct aa_profile`, `struct aa_policy`, `struct aa_ruleset`, `struct aa_policydb`, and `struct aa_load_ent` are the main objects manipulated here.
- `aa_alloc_pdb()`, `aa_pdb_free_kref()`, `aa_alloc_ruleset()`, `aa_alloc_profile()`, and `aa_free_profile()` handle lifetime management.
- `aa_compute_profile_mediates()` computes the label mediation bitmap from rule classes.
- `aa_find_child()`, `aa_lookupn_profile()`, and `aa_fqlookupn_profile()` provide profile lookup.
- `aa_alloc_null()` and `aa_new_learning_profile()` create placeholder or complain-mode learning profiles.
- `aa_may_manage_policy()`, `aa_replace_profiles()`, and `aa_remove_profiles()` implement policy administration operations.

## Control Flow
Profile allocation initializes hierarchical policy metadata, a one-entry label vector, a default ruleset, a proxy, and default signal behavior. Freeing unwinds children, parent and namespace references, attachment data, rulesets, rhashtable profile data, hashes, raw load data, and label internals.

Policy replacement starts by unpacking serialized load data into `aa_load_ent` objects. It normalizes target namespace selection, deduplicates rawdata, looks up existing profiles and rename targets, creates missing ancestors as null profiles, creates AppArmor filesystem entries, then performs all replacements under the namespace lock. Existing labels are replaced through the label subsystem so tasks can update to the newest profile.

Policy removal parses optional namespace-qualified names, removes either a namespace subtree or a single profile, bumps namespace revision, updates labels, and audits the result.

## Dependencies
- AppArmor label, namespace, policy unpack, capability, file, IPC, path, resource, and audit helpers.
- Kernel RCU lists, mutex locking, credentials, user namespaces, rhashtables, and reference counting.
- AppArmor filesystem helpers for profile and rawdata visibility.

## Integration Points
- Receives loaded profiles from `policy_unpack.c`.
- Uses `policy_ns.c` to prepare and remove namespaces.
- Updates label trees consumed by credentials, task confinement, secid mapping, and audit.
- Enforces policy administration rules for AppArmor filesystem write interfaces.

## Risks
- Namespace locking and RCU list replacement must preserve readers while atomically updating policy.
- Replacement deduplication and rawdata refcounts can create subtle lifetime issues.
- Missing ancestor creation intentionally inserts null profiles, which affects enforcement until real parents are loaded.
- Administration checks mix user namespace root, `CAP_MAC_ADMIN`, AppArmor capability mediation, lock-policy state, and object credential subset checks.
- Failure during atomic load must audit all affected profiles and free partially prepared entries.

## Test/Build Signals
- Build coverage requires core AppArmor policy support.
- Audit status records for profile load, replace, remove, and failed atomic loads are key runtime signals.
- Tests should cover duplicate loads, `noreplace`, rename replacement, child inheritance, missing ancestors, immutable profiles, namespace-qualified loads, and removal of profiles versus namespaces.
