# Research: sources/linux/drivers/w1/w1_family.c

## Purpose
`w1_family.c` maintains the registry of 1-Wire slave family drivers. It lets family modules register and unregister `struct w1_family` instances, tracks family references, and reconnects already discovered slaves when a better family driver appears or disappears.

## Important APIs/data structures
- `w1_flock`: spinlock protecting the family list and refcount operations.
- `w1_families`: global list of registered families.
- `w1_register_family()` and `w1_unregister_family()`: exported module APIs.
- `w1_family_registered()`: lookup by family id, called with `w1_flock` held.
- `__w1_family_get()` and `w1_family_put()`: family reference helpers.

## Control flow
- Registration scans for duplicate family ids, initializes the new family refcount, appends it to the list, unlocks, and calls `w1_reconnect_slaves(newf, 1)` so default-bound devices can rebind.
- Unregistration removes the matching family from the list, calls `w1_reconnect_slaves(fent, 0)` so devices using that family detach/rebind, then waits until the family refcount reaches zero.
- Family lookup walks the list under the caller-held spinlock and returns a matching family pointer.
- Refcount put/get update the atomic family counter under or adjacent to `w1_flock`.

## Dependencies
- Internal w1 declarations from `w1_internal.h`.
- `w1_reconnect_slaves()` implemented in `w1.c`.
- Kernel list, spinlock, atomic, sleep, signal, and export APIs.

## Integration points
- Slave family modules call `w1_register_family()` from `module_w1_family()` or manual init.
- `w1_attach_slave_device()` uses `w1_family_registered()` when binding discovered ROM family ids.
- Unregister paths wait for active `struct w1_slave` references to drop before module unload completes.

## Risks
- Unregistration can block while waiting for active family users; long-running sysfs operations delay module removal.
- The comment says "deatch", but behavior is detach/reconnect; changes must preserve default-family rebinding semantics.
- `w1_register_family()` calls reconnect even if duplicate registration failed, because the call happens after unlock unconditionally; this should be considered when changing error paths.
- Lookup requires external locking; using `w1_family_registered()` without `w1_flock` would be unsafe.

## Test/build signals
- Exported symbols: `w1_register_family` and `w1_unregister_family`.
- Runtime signal: loading a family module can rebind devices previously attached to the default family.
- Unloading a family waits with `Waiting for family ... refcnt=...` messages if slaves are still active.
