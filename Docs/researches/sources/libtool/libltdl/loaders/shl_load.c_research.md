# Research: sources/libtool/libltdl/loaders/shl_load.c

## Purpose
This file implements the `lt_shl_load` backend for HP-UX systems that expose the `shl_load`/`shl_findsym` API. It adapts HP-UX shared-library loading into libltdl's generic `lt_dlvtable` interface.

## Important APIs/Data Structures
- `get_vtable(lt_user_data)`: allocates and returns the singleton `lt_dlvtable` for the backend.
- Backend entry points:
  - `vm_open`: opens a module with `shl_load`.
  - `vm_close`: unloads with `shl_unload`.
  - `vm_sym`: resolves a symbol with `shl_findsym`.
  - `vl_exit`: clears the singleton vtable pointer.
- Global state:
  - `vtable`: singleton backend descriptor.
  - `static shl_t self`: cached handle for the main program image.
- Build-time constants:
  - `LT_BIND_FLAGS` combines `BIND_IMMEDIATE`, `BIND_NONFATAL`, and `DYNAMIC_PATH` plus harmless zero defaults for missing platform macros.

## Control Flow
- `get_vtable` lazily allocates the loader descriptor, fills in the backend hooks, records `loader_data`, and rejects reuse with different loader data via `INIT_LOADER`.
- `vm_open` first ensures `self` is initialized by asking `shl_findsym` for `"main"` against a null-ish handle. If `filename` is `NULL`, it returns `self` for "open self"; otherwise it calls `shl_load(filename, LT_BIND_FLAGS, 0L)`.
- If `shl_load` fails, `vm_open` reports `CANNOT_OPEN`.
- `vm_close` calls `shl_unload` for non-null module handles and reports `CANNOT_CLOSE` on failure.
- `vm_sym` rejects a null module as `INVALID_HANDLE`; otherwise it asks `shl_findsym` to resolve the symbol and reports `SYMBOL_NOT_FOUND` when the API returns success but no address.
- `vl_exit` only nulls `vtable`; handle lifecycle is managed by callers through `lt_dlclose`.

## Dependencies
- Internal headers: `lt__private.h`, `lt_dlloader.h`.
- HP-UX loader header: `<dl.h>` when `HAVE_DL_H` is defined.
- Internal helpers/macros: `lt__zalloc`, `LT__SETERROR`, `LT__UNUSED`.
- External HP-UX APIs: `shl_load`, `shl_unload`, `shl_findsym`, `shl_t`, `TYPE_UNDEFINED`.

## Integration Points
- `ltdl.c` can discover this backend through its exported renamed symbol `shl_load_LTX_get_vtable` when the loader is preopened.
- `lt_dlloader_add` in `lt_dlloader.c` consumes the returned `lt_dlvtable`; this backend sets priority `LT_DLLOADER_APPEND`, so it is tried after prepended loaders such as `lt_preopen`.
- `lt_dlsym` in `ltdl.c` uses this backend's `find_sym` function with either raw symbol names or libtool-composed `_LTX_` names.

## Risks
- The file is inherently platform-specific; on non-HP-UX systems it is only meaningful as an optional build target.
- `vm_open` contains a redundant early `shl_load` call before the `filename == NULL` branch; the second branch determines the real return value, so the first call is wasted work and could have side effects on some platforms.
- The cached `self` handle is global and unsynchronized.
- Error reporting depends on coarse libltdl error codes rather than preserving native `shl_*` diagnostics.

## Test/Build Signals
- `ltdl.mk` builds this file into the convenience module `libltdl/shl_load.la`, not the always-linked core.
- The vtable name is `"lt_shl_load"`, which is the identifier callers would see through loader-list introspection.
- The backend advertises append priority, signaling it is a fallback backend behind preopen/bootstrap loaders.
