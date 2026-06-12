# Research: sources/linux/security/landlock/ruleset.c

## Purpose
Implements Landlock ruleset creation, rule insertion, domain merging/inheritance, rule lookup, layer-mask initialization, and ruleset lifetime management.

## Important APIs and Data Structures
- `landlock_create_ruleset()` creates a one-layer mutable ruleset with handled access masks.
- `landlock_insert_rule()` inserts or extends one rule in the proper RB tree.
- `landlock_merge_ruleset()` creates an immutable domain by inheriting a parent domain and merging a new ruleset as the youngest layer.
- `landlock_find_rule()` searches a ruleset tree by inode object or network port key.
- `landlock_unmask_layers()` clears fulfilled access bits from a per-layer matrix.
- `landlock_init_layer_masks()` populates layer masks for filesystem or network access requests.

## Control Flow
Mutable rulesets start with one layer and zero rules. Adding a duplicate rule ORs access rights. Merging creates a new domain with one more layer than the parent, copies parent rule trees and access masks, links hierarchy nodes, upgrades handled access masks, and inserts the new ruleset's rules as the new layer. Freeing walks RB trees, drops object refs for inode keys, drops hierarchy refs, and frees memory. Deferred freeing uses workqueues for credential-free contexts.

## Dependencies
Depends on RB trees, mutexes, refcounts, workqueues, flex-array allocation, Landlock object lifetime, access masks, hierarchy/domain helpers, and optional INET network tree support.

## Integration Points
Core storage layer for filesystem rules from `fs.c`, network rules from `net.c`, credential domains from `cred.c`, and domain audit metadata from `domain.c`.

## Risks
Locking order matters when merging parent/source rulesets. Object-pointer keys require refcounting, while network-port keys do not. Layer levels are one-based in rules but zero-based in access-mask arrays. `LANDLOCK_MAX_NUM_LAYERS` and `LANDLOCK_MAX_NUM_RULES` bounds are enforced here.

## Test/Build Signals
Build-time `BUILD_BUG_ON()` checks validate field widths. Runtime tests should cover duplicate rule extension, parent inheritance, multi-layer access intersection, network and inode lookup, deferred free, and max-layer `-E2BIG`.
