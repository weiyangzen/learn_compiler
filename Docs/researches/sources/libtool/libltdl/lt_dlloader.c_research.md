# Research: sources/libtool/libltdl/lt_dlloader.c

## Purpose
This file manages libltdl's global registry of loader backends. It is the control plane that stores `lt_dlvtable` instances, preserves their ordering, exposes iteration and lookup, and safely removes loaders when no open modules still depend on them.

## Important APIs/Data Structures
- Global loader list: `static SList *loaders`.
- Public loader-registry APIs:
  - `lt_dlloader_add(const lt_dlvtable *vtable)`.
  - `lt_dlloader_next(lt_dlloader loader)`.
  - `lt_dlloader_get(lt_dlloader loader)`.
  - `lt_dlloader_remove(const char *name)`.
  - `lt_dlloader_find(const char *name)`.
- Internal callback:
  - `loader_callback(SList *item, void *userdata)` matches loader names against boxed `SList` nodes.
- Optional debug helper under `LT_DEBUG_LOADERS`: `lt_dlloader_dump`.

## Control Flow
- `lt_dlloader_add` validates the incoming `lt_dlvtable` shape, boxes it into an `SList` node, and inserts it at the head or tail depending on `vtable->priority`.
- `lt_dlloader_next` is an iterator over the boxed list; passing `NULL` yields the head.
- `lt_dlloader_get` non-destructively unboxes a loader node to recover the `lt_dlvtable *`.
- `lt_dlloader_find` delegates to `slist_find` with `loader_callback`.
- `lt_dlloader_remove` performs the complex safety checks:
  - find the named vtable;
  - register a temporary interface key via `lt_dlinterface_register`;
  - iterate all open handles with `lt_dlhandle_iterate`;
  - refuse removal if any live handle still points at that vtable, distinguishing resident-module use from removable-module use;
  - call the backend's `dlloader_exit` hook if present;
  - remove the boxed node from the list with `slist_remove` and return the unboxed vtable to the caller for freeing.

## Dependencies
- Internal headers: `lt__private.h`, `lt_dlloader.h`.
- Internal list utilities from `slist.c`: `slist_box`, `slist_cons`, `slist_concat`, `slist_tail`, `slist_foreach`, `slist_find`, `slist_remove`, `slist_unbox`.
- Module-handle introspection APIs implemented in `ltdl.c`: `lt_dlinterface_register`, `lt_dlhandle_iterate`, `lt_dlisresident`, `lt_dlinterface_free`.
- Allocation-failure policy via `lt__alloc_die`.

## Integration Points
- `ltdl.c` calls `lt_dlloader_add` during `loader_init`, iterates the registry in `tryall_dlopen`, and removes every loader during `lt_dlexit`.
- Individual backend source files such as `preopen.c` and `shl_load.c` contribute `lt_dlvtable` objects that are stored here.
- The interface-registration mechanism from `ltdl.c` is used here as an internal reachability check, even when no special interface filter callback is needed.

## Risks
- Global mutable state is unsynchronized.
- Loader ordering affects resolution behavior; prepend vs append is semantically significant and easy to get wrong in a new backend.
- `lt_dlloader_remove` treats resident-module references specially by suppressing `REMOVE_LOADER`, which can hide why a loader remained installed.
- The module registry assumes `lt_dlvtable->name` is unique; duplicate names would make lookup/removal ambiguous.

## Test/Build Signals
- This file is in the core source list in `ltdl.mk`.
- The optional `LT_DEBUG_LOADERS` dump facility indicates maintainers expected ordering/registration bugs during integration.
- The remove path exercises several cross-file APIs and is a strong signal of integration correctness when tested.
