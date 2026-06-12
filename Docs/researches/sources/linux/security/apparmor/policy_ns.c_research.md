# Research: sources/linux/security/apparmor/policy_ns.c

## Purpose
`policy_ns.c` implements AppArmor policy namespaces. Namespaces isolate visible profile sets, provide per-namespace unconfined profiles, maintain namespace hierarchy and visibility, and create or remove namespace entries in the AppArmor filesystem interface.

## Important APIs/Data Structures
- Global `root_ns` is the root AppArmor namespace, and `kernel_t` is the kernel label.
- `aa_ns_visible()` and `aa_ns_name()` decide whether and how one namespace is visible from another.
- `alloc_ns()`, `aa_free_ns()`, and local `alloc_unconfined()` handle namespace and unconfined profile lifetime.
- `__aa_lookupn_ns()`, `aa_lookupn_ns()`, `__aa_find_or_create_ns()`, and `aa_prepare_ns()` lookup or create namespaces.
- `__aa_remove_ns()`, `destroy_ns()`, and `__ns_list_release()` recursively remove namespace contents.
- `aa_alloc_root_ns()` and `aa_free_root_ns()` initialize and tear down the root namespace.

## Control Flow
Namespace allocation initializes policy hierarchy metadata, sub-namespace and rawdata lists, the namespace lock and waitqueue, a special unconfined profile, the null-profile counter, and the label set. Namespace creation under a parent checks maximum depth, creates filesystem entries, links into the parent `sub_ns` list, and takes a list reference.

Lookup walks hierarchical namespace names separated by `//`. Removal deletes the namespace from the parent list, destroys contained profiles and child namespaces, redirects the namespace unconfined label to the parent unconfined label, removes AppArmor filesystem entries, and drops references.

Root namespace initialization creates `root` and a separate `kernel_t` unconfined label.

## Dependencies
- AppArmor policy, label, credential, and AppArmor filesystem helpers.
- Kernel list, mutex, slab, RCU list, waitqueue, and reference-counting primitives.
- Namespace hierarchy limits such as `MAX_NS_DEPTH`.

## Integration Points
- `policy.c` uses `aa_prepare_ns()` for namespace-qualified policy loads and `__aa_remove_ns()` for namespace removal.
- Procattr, secid, and audit rendering use namespace visibility and names.
- Label sets inside each namespace are used by profile replacement and task confinement.

## Risks
- Parent and child namespace locks use nesting levels; incorrect lock order can deadlock.
- Namespace removal must update labels and proxies so confined tasks do not retain stale namespace state.
- Root namespace allocation has special ownership: `root_ns->unconfined` and the namespace share references.
- Visibility rules hide names as `"---"` when viewed outside permitted namespace scope.

## Test/Build Signals
- Build coverage requires AppArmor namespace support.
- Runtime signals include AppArmor filesystem namespace directories and audit namespace names.
- Tests should cover hierarchical lookup, duplicate namespace creation, max depth, namespace-qualified profile loading, namespace removal with child profiles, and visibility from parent versus unrelated namespaces.
