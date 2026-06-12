# Research: sources/libtool/libltdl/loaders/preopen.c

## Purpose
This file implements the `lt_preopen` loader, a libltdl backend that emulates dynamic loading by resolving symbols from statically linked `lt_dlsymlist` tables instead of the operating system's shared-library loader. It is the bootstrap loader used by `ltdl.c` so libltdl can discover other prelinked loader backends and application-provided preloaded modules.

## Important APIs/Data Structures
- `get_vtable(lt_user_data)`: lazily allocates and initializes the singleton `lt_dlvtable` for this loader.
- `lt_dlpreload_default`, `lt_dlpreload`, `lt_dlpreload_open`: public preload-management entry points implemented here.
- `vm_open`, `vm_close`, `vm_sym`: backend hooks wired into the `lt_dlvtable`.
- `symlist_chain`: internal linked-list node holding one `const lt_dlsymlist *`.
- Global state:
  - `preloaded_symlists`: active chain of preloaded symbol tables.
  - `default_preloaded_symbols`: symbol list remembered before `lt_dlinit`.
  - `vtable`: singleton loader descriptor.
- `lt_dlsymlist` convention from `ltdl.h`: a table begins with originator/module header entries and then symbol records; an `@INIT@` pseudo-entry can carry an initializer callback.

## Control Flow
- `get_vtable` allocates the loader descriptor once, fills the function pointers, records caller-supplied `loader_data`, and rejects reinitialization with mismatched loader data via `INIT_LOADER`.
- `vl_init` resets the active symlist chain and replays `default_preloaded_symbols` through `lt_dlpreload`.
- `lt_dlpreload` either appends a new symbol list with `add_symlist` or resets the active lists back to only the default set.
- `add_symlist` deduplicates by pointer identity, prepends a `symlist_chain` node, and runs an optional `@INIT@` callback from `symlist[1]`.
- `vm_open` scans every registered symlist for a header entry matching `filename` or the synthetic `"@PROGRAM@"` self-module name. It only succeeds when the module header is followed by at least one real symbol entry.
- `vm_sym` treats the `lt_module` as an `lt_dlsymlist *`, skips the originator/module header and optional `@INIT@`, and linearly searches for the requested symbol name.
- `lt_dlpreload_open` walks symlists matching a requested `originator`, calls `lt_dlopen` on each module entry, then invokes a caller callback on each opened handle. This is how `ltdl.c` initializes prelinked loader modules.
- `vl_exit` releases only the wrapper chain nodes with `free_symlists`; the symbol tables themselves are assumed to be static.

## Dependencies
- Internal headers: `lt__private.h`, `lt_dlloader.h`.
- Memory helpers/macros from libltdl internals: `lt__zalloc`, `FREE`, `STREQ`, `STRNEQ`, `LT__SETERROR`.
- Public types and functions from the wider libltdl subset: `lt_dlsymlist`, `lt_dlhandle`, `lt_dlopen`, `lt_dlpreload_callback_func`, `lt_dlvtable`.

## Integration Points
- `ltdl.c` bootstraps libltdl by calling this file's renamed `preopen_LTX_get_vtable`.
- `lt_dlpreload_default` is expected to be called before or after `lt_dlinit`; `vl_init` makes sure deferred defaults become active.
- `lt_dlpreload_open` is used by `ltdl.c` to iterate preloaded loader modules and invoke their exported `get_vtable` routines indirectly.
- `lt_dlsym` in `ltdl.c` relies on the naming convention established here (`<module>_LTX_<symbol>` and raw symbol names).

## Risks
- State is process-global and unsynchronized; concurrent preload mutations would race.
- Module lookup and symbol lookup are linear scans across chained tables, so very large preload sets could become expensive.
- `add_symlist` deduplicates only by pointer identity, not semantic content; duplicate logical tables at different addresses will both be registered.
- The cast from data pointer to function pointer for `@INIT@` is non-portable in strict C terms, though widely used in systems code.
- `vm_open` treats modules with only header entries as nonexistent, which can mask configuration mistakes by falling through to later loaders.

## Test/Build Signals
- `ltdl.mk` includes `libltdl/loaders/preopen.c` in the core `libltdl` sources, indicating this backend is always built as part of the library.
- The source renames `get_vtable` with a `_LTX_`-style symbol prefix so it can be discovered through the same preloaded-symbol mechanism it implements.
- Error paths are explicit through `NO_SYMBOLS`, `FILE_NOT_FOUND`, `SYMBOL_NOT_FOUND`, and `CANNOT_OPEN`, giving concrete signals for loader bootstrap failures.
