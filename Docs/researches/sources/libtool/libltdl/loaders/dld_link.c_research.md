# Research: sources/libtool/libltdl/loaders/dld_link.c

## Purpose
This file implements a libltdl loader backend for systems using the `dld` dynamic-linking API.

## Important APIs/data structures
- Exports `dld_link_LTX_get_vtable` via preprocessor renaming of `get_vtable`.
- Static callbacks implementing the `lt_dlvtable` contract: `vl_exit`, `vm_open`, `vm_close`, `vm_sym`.
- Static singleton `lt_dlvtable *vtable`.
- External `dld` APIs: `dld_link`, `dld_unlink_by_file`, and `dld_get_func`.

## Control flow
`get_vtable` lazily allocates and initializes a singleton loader vtable, names it `lt_dld_link`, assigns its callbacks, and rejects reuse with different `loader_data`. `vm_open` duplicates the filename into module-private storage and calls `dld_link`; on failure it records `CANNOT_OPEN` and frees the copied name. `vm_close` uses the stored filename to unlink the module with `dld_unlink_by_file`, freeing the duplicated string on success. `vm_sym` resolves a symbol through `dld_get_func` and records `SYMBOL_NOT_FOUND` if necessary. `vl_exit` simply forgets the singleton pointer.

## Dependencies
- Internal libltdl headers `lt__private.h` and `lt_dlloader.h`.
- `<dld.h>` when `HAVE_DLD_H` is defined.
- Allocation and error helpers from libltdl internals.

## Integration points
- Registered through the standard loader vtable interface defined in `lt_dlloader.h`.
- Uses `lt__strdup`, `FREE`, and `LT__SETERROR` from private libltdl infrastructure.

## Risks
- The loader stores the filename string as the module handle rather than an opaque system handle, so correctness depends on `dld_unlink_by_file` accepting the exact copied path.
- `vl_exit` nulls the global singleton without freeing it, which assumes process-lifetime ownership or acceptable leakage.
- Reusing `get_vtable` with different `loader_data` is treated as an initialization error.

## Test/build signals
- Successful backend registration depends on `get_vtable` returning a populated vtable.
- Runtime failures surface as libltdl error codes `CANNOT_OPEN`, `CANNOT_CLOSE`, and `SYMBOL_NOT_FOUND`.
