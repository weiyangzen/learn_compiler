# Research: sources/libtool/libltdl/ltdl.c

## Purpose
This is the main libltdl runtime. It provides the portable `lt_dl*` API surface, bootstraps loader backends, manages the global module-handle list, parses libtool archive files, searches module paths, loads dependency libraries, resolves symbols, and exposes module metadata and per-caller attachment points.

## Important APIs/Data Structures
- Global runtime state:
  - `initialized`: reference-counted library initialization depth.
  - `handles`: singly linked list of live `lt_dlhandle` objects.
  - `user_search_path`: caller-configurable module search path.
- Major exported APIs:
  - Lifecycle: `lt_dlinit`, `lt_dlexit`.
  - Search path: `lt_dladdsearchdir`, `lt_dlinsertsearchdir`, `lt_dlsetsearchpath`, `lt_dlgetsearchpath`, `lt_dlforeachfile`.
  - Advice: `lt_dladvise_init`, `lt_dladvise_destroy`, `lt_dladvise_ext`, `lt_dladvise_resident`, `lt_dladvise_local`, `lt_dladvise_global`, `lt_dladvise_preload`.
  - Loading: `lt_dlopen`, `lt_dlopenext`, `lt_dlopenadvise`, `lt_dlclose`, `lt_dlsym`, `lt_dlerror`.
  - Metadata/interfaces: `lt_dlmakeresident`, `lt_dlisresident`, `lt_dlinterface_register`, `lt_dlinterface_free`, `lt_dlcaller_set_data`, `lt_dlcaller_get_data`, `lt_dlgetinfo`, `lt_dlhandle_iterate`, `lt_dlhandle_fetch`, `lt_dlhandle_map`.
- Important internal structures and helpers:
  - `struct lt__handle` and `struct lt__advise` are declared in private headers but are manipulated throughout this file.
  - Search/path helpers: `canonicalize_path`, `argzize_path`, `foreach_dirinpath`, `find_file`, `find_handle`.
  - Archive helpers: `parse_dotla_file`, `trim`, `find_module`, `load_deplibs`, `unload_deplibs`.
  - Loader helpers: `loader_init`, `tryall_dlopen`, `try_dlopen`, `tryall_dlopen_module`.
  - Interface helper payload: `lt__interface_id`.

## Control Flow
- Initialization:
  - `lt_dlinit` increments `initialized`, installs `lt__alloc_die_callback`, resets global lists/path on the first entry, registers the built-in preopen loader, then optionally preloads other loader modules and initializes them through `lt_dlpreload_open`.
  - `lt_dlexit` decrements `initialized` and only performs real teardown on the final exit. It closes nonresident modules in increasing refcount layers, then removes registered loaders and frees `user_search_path`.
- Module opening:
  - `lt_dlopen` is a trivial wrapper to `lt_dlopenadvise`.
  - `lt_dlopenext` builds an `lt_dladvise` with `try_ext=1`.
  - `lt_dlopenadvise` validates advice flags, then either delegates directly to `try_dlopen` or tries extension variants (`.la`, module extension, shared extension) until a matching file is found or all options fail.
  - `try_dlopen` handles several cases:
    - self-open (`filename == NULL`) creates a resident handle and asks all loaders to open the main program;
    - preloaded module lookup via the `lt_preopen` loader;
    - libtool archive parsing for `.la` files;
    - raw module loading through search-path probing and direct attempts.
  - Successful new handles are inserted at the head of `handles` with `ref_count = 1`.
- Libtool archive handling:
  - `.la` files are found through configured search paths if no explicit directory was supplied.
  - `parse_dotla_file` extracts `dlname`, `old_library`, `libdir`, `dependency_libs`, and `installed`.
  - `load_deplibs` parses `dependency_libs`, temporarily extends the search path for `-L`/`-R` entries, and loads dependency modules in reverse order with `lt_dlopenext`.
  - `find_module` tries the preloaded old archive name first, then installed and uninstalled module locations.
- Symbol resolution:
  - `lt_dlsym` first attempts libtool-style composed names (`<prefix><module>_LTX_<symbol>`) when the handle has a module name, then falls back to raw symbol names, both through the loader backend's `find_sym`.
- Closing and metadata:
  - `lt_dlclose` validates membership in `handles`, decrements `ref_count`, unloads via backend `module_close` and `unload_deplibs` when the count reaches zero, and refuses to fully close resident modules.
  - Interface-data APIs manage a per-handle dynamically resized array of `(key, data)` pairs.
  - Handle iteration and lookup APIs traverse `handles`, optionally filtering with caller-supplied interface callbacks.

## Dependencies
- Internal headers: `lt__private.h`, `lt_system.h`, `lt_dlloader.h`.
- Helper modules in this subset:
  - `lt__alloc.c` for memory and duplication helpers.
  - `lt__argz.c` for path parsing and ordered filename buffers.
  - `lt__dirent.c` / system dirent for directory scanning.
  - `lt__strl.c` or native `strl*` in portability code paths.
  - `lt_dlloader.c` for backend registry operations.
  - `lt_error.c` for all error signaling.
  - `preopen.c` and optional loader backends through `get_vtable`.
- Build-time configuration macros strongly shape behavior: `LTDLOPEN`, `HAVE_LIBDLLOADER`, `LTDL_DLOPEN_DEPLIBS`, `LT_MODULE_EXT`, `LT_SHARED_EXT`, `LT_MODULE_PATH_VAR`, `LT_DLSEARCH_PATH`, `LT_OBJDIR`, `LT_LIBEXT`, `LT_LIBPREFIX`, platform path separators, and more.
- Standard library/system APIs: file I/O, `access`, directory iteration, environment access, ctype/string utilities.

## Integration Points
- `ltdl.h` is the public declaration surface for the exported APIs implemented here.
- `ltdl.mk` builds this file into both shared and convenience libltdl variants and coordinates which optional loader modules are preopened for bootstrap.
- Loader backends consume `lt_dladvise` flags set here and are scheduled through the registry managed in `lt_dlloader.c`.
- Applications interact with this file almost exclusively through `ltdl.h`, but internal loader modules reach back in through `lt_dlpreload`, `lt_dlopen`, `lt_dlsym`, and metadata APIs.

## Risks
- The runtime is heavily global and not thread-safe: `initialized`, `handles`, search paths, and error state are shared mutable process-wide data.
- Complex teardown logic in `lt_dlexit` compensates for recursive dependency closes; regressions here can cause use-after-free or leaked handles.
- `lt_dlhandle_map` never advances `cur` after invoking the callback, so if the callback returns `0` and does not mutate the list or iterator state, the loop appears non-progressing. That is a concrete behavioral risk in this implementation.
- `load_deplibs` partially ignores dependency-load failures by design, which improves robustness but can defer real linkage problems to later symbol-resolution failures.
- `.la` parsing is permissive and string-based; malformed or hostile archive contents can trigger surprising search behavior.
- Several operations depend on exact pointer relationships, such as `lt_dlinsertsearchdir`'s `before` pointer and `argz` offset conversions.

## Test/Build Signals
- This is the largest and most central file in the subset and appears in the core `libltdl` source list in `ltdl.mk`.
- Build-time feature macros determine major branches, so meaningful validation needs coverage for at least preopen-only loading, `.la` parsing, raw shared-module loading, and search-path enumeration.
- Error constants such as `FILE_NOT_FOUND`, `CONFLICTING_FLAGS`, `INVALID_HANDLE`, `CLOSE_RESIDENT_MODULE`, and `NO_MEMORY` provide observable signals for branch coverage.
