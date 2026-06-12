# Research: sources/linux/kernel/livepatch/shadow.c

## Purpose
`shadow.c` implements the livepatch shadow variable API, which attaches patch-private data to arbitrary kernel objects by an `<obj, id>` key. It lets livepatch code maintain additional state without changing the original object layout.

## Important APIs and Data Structures
The private `struct klp_shadow` stores the hash node, RCU head, parent object pointer, id, and flexible data buffer. The global `klp_shadow_hash` is protected for mutation by `klp_shadow_lock` and read under RCU. Public exported APIs are `klp_shadow_get()`, `klp_shadow_alloc()`, `klp_shadow_get_or_alloc()`, `klp_shadow_free()`, and `klp_shadow_free_all()`.

## Control Flow
Lookup walks the RCU hash bucket for the object address. Allocation first tries an unlocked RCU lookup, speculatively allocates, then rechecks under the spinlock to avoid duplicate `<obj, id>` entries. Free operations remove matching entries under the spinlock, call an optional destructor, and defer structure freeing with `kfree_rcu()`.

## Dependencies
It depends on kernel hashtable helpers, RCU, spinlocks, slab allocation, and the livepatch public typedefs for constructor/destructor callbacks.

## Integration Points
Livepatch modules call these exported functions from their patch code and callbacks. The API is independent from the core transition engine but is commonly used to carry semantic state across patched function versions.

## Risks
The caller owns locking for the shadow data itself; this file only protects the registry. Constructors run under a spinlock and must not sleep. Object pointer reuse can be dangerous if callers fail to free shadow data at the right object lifetime boundary.

## Test/Build Signals
Build coverage comes with livepatch support. Runtime signals include duplicate allocation WARNs, constructor failure errors, and leak/use-after-free bugs caught by RCU, KASAN, or livepatch shadow variable selftests.
