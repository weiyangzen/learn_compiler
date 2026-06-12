# Research: sources/libtool/libltdl/ltdl.h

## Purpose
This header is the public API contract for GNU libltdl's portable dynamic-loading interface. It exposes opaque handle types, module-loading functions, preloading support, search-path management, module metadata, and caller attachment hooks.

## Important APIs/Data Structures
- Primary opaque types:
  - `lt_dlhandle`: opaque loaded-module handle (`struct lt__handle *`).
  - `lt_dladvise`: declared in `lt_dlloader.h`, configured through advice functions.
  - `lt_dlinterface_id`: opaque key for per-caller handle metadata.
- Core APIs:
  - Initialization/finalization: `lt_dlinit`, `lt_dlexit`.
  - Search paths: `lt_dladdsearchdir`, `lt_dlinsertsearchdir`, `lt_dlsetsearchpath`, `lt_dlgetsearchpath`, `lt_dlforeachfile`.
  - Advice: `lt_dladvise_init`, `lt_dladvise_destroy`, `lt_dladvise_ext`, `lt_dladvise_resident`, `lt_dladvise_local`, `lt_dladvise_global`, `lt_dladvise_preload`.
  - Loading: `lt_dlopen`, `lt_dlopenext`, `lt_dlopenadvise`, `lt_dlsym`, `lt_dlerror`, `lt_dlclose`.
  - Preload support: `lt_dlsymlist`, `lt_dlpreload`, `lt_dlpreload_default`, `lt_dlpreload_open`, `LTDL_SET_PRELOADED_SYMBOLS()`.
  - Metadata and interfaces: `lt_dlgetinfo`, `lt_dlinterface_register`, `lt_dlcaller_set_data`, `lt_dlcaller_get_data`, `lt_dlhandle_iterate`, `lt_dlhandle_fetch`, `lt_dlhandle_map`.
  - Deprecated residency API: `lt_dlmakeresident`, `lt_dlisresident`.
- Public structures:
  - `lt_dlsymlist { const char *name; void *address; }`.
  - `lt_dlinfo { filename, name, ref_count, is_resident, is_symglobal, is_symlocal }`.
- Macros:
  - `LT_STRLEN(s)` null-safe string-length helper.
  - `lt_preloaded_symbols` alias to the program's generated symbol table.

## Control Flow
- This file does not implement runtime behavior, but it defines the allowed call sequences:
  - initialize with `lt_dlinit`;
  - optionally configure paths or advice;
  - open modules and resolve symbols;
  - query metadata or attach caller data;
  - close handles and finalize with `lt_dlexit`.
- The preload macros establish the naming/linkage convention that `preopen.c` and `ltdl.c` consume during bootstrap.

## Dependencies
- Public subordinate headers: `<libltdl/lt_system.h>`, `<libltdl/lt_error.h>`, `<libltdl/lt_dlloader.h>`.
- On native Windows (excluding Cygwin), `<io.h>` is included to support the public surface on that platform.
- Uses `LT_BEGIN_C_DECLS`, `LT_END_C_DECLS`, and `LT_SCOPE` macros from the support headers.

## Integration Points
- `ltdl.c` is the implementation for the exported functions declared here.
- `preopen.c` depends on the `lt_dlsymlist` format and the `lt_preloaded_symbols` naming convention declared here.
- Applications and other libtool-generated components include this header to interact with libltdl without exposing internal structures.
- `ltdl.mk` installs this header as `include_HEADERS += libltdl/ltdl.h` when `INSTALL_LTDL` is enabled.

## Risks
- Because `lt_dlhandle` is opaque, any ABI drift in the internal `struct lt__handle` must remain invisible to callers; this header constrains that boundary.
- The API exposes process-global concepts such as error state and search paths without any thread-safety contract.
- `lt_dlinsertsearchdir` uses a raw `before` pointer into the current search-path string, which is unusual and easy for callers to misuse.

## Test/Build Signals
- The install stanza in `ltdl.mk` shows this header is part of the supported external interface, not just internal plumbing.
- Presence of deprecated residency APIs signals compatibility requirements with older libltdl consumers.
