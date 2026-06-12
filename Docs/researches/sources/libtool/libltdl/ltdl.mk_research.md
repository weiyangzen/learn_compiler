# Research: sources/libtool/libltdl/ltdl.mk

## Purpose
This makefile fragment defines how libltdl is compiled, installed, and packaged inside the libtool build. It wires together the core sources, optional loader modules, generated portability headers, and installation modes for shared and convenience variants.

## Important APIs/Data Structures
- Automake variables and targets:
  - `AM_CPPFLAGS`, `AM_LDFLAGS`, `LTDL_VERSION_INFO`.
  - `libltdl_libltdl_la_SOURCES`, `libltdl_libltdl_la_CPPFLAGS`, `..._LDFLAGS`, `..._LIBADD`, `..._DEPENDENCIES`.
  - `libltdl_libltdlc_la_*` for the convenience variant.
  - `EXTRA_LTLIBRARIES` entries for optional loader modules such as `dlopen.la`, `dld_link.la`, `dyld.la`, `load_add_on.la`, `loadlibrary.la`, `shl_load.la`.
  - Generated-header rules for `libltdl/libltdl/lt__argz.h`.
- Installation conditionals:
  - `INSTALL_LTDL`.
  - `CONVENIENCE_LTDL`.
  - `LTARGZH_EXISTS`.

## Control Flow
- The snippet augments compile flags so libltdl sources see `LT_CONFIG_H`, `LTDL`, and the correct include paths even in subpackage or `nostdinc` builds.
- When `INSTALL_LTDL` is enabled, it installs the public headers and shared library `libltdl/libltdl.la`.
- When `CONVENIENCE_LTDL` is enabled, it additionally builds `libltdl/libltdlc.la`.
- The core source list always includes `preopen.c`, `lt__alloc.c`, `lt_dlloader.c`, `lt_error.c`, `ltdl.c`, `ltdl.h`, and `slist.c`, while portability fallbacks such as `lt__dirent.c`, `lt__strl.c`, and `lt__argz.c` are distributed for conditional use.
- Optional backend loaders are built as convenience modules from PIC objects so they can themselves be preopened by libltdl.
- A small build rule copies `lt__argz_.h` to a generated `lt__argz.h` when required.

## Dependencies
- Depends on Automake/Libtool conventions: `*_LTLIBRARIES`, `*_la_SOURCES`, `*_LIBADD`, `EXTRA_DIST`, `CLEANFILES`, `MOSTLYCLEANFILES`.
- Pulls in external variables from configure and surrounding makefiles: `LT_CONFIG_H`, `LTDLOPEN`, `LT_DLPREOPEN`, `LT_DLLOADERS`, `LIBADD_DLOPEN`, `LIBADD_SHL_LOAD`, `LIBOBJS`, `LTLIBOBJS`, `mkinstalldirs`, install conditionals.

## Integration Points
- The runtime bootstrap in `ltdl.c` depends on the loader modules listed here being built as preopenable PIC convenience libraries.
- The source inventory here is the authoritative build graph for the files in this subset.
- Header installation lines connect the public declarations in `ltdl.h`, `lt_system.h`, `lt_error.h`, and `lt_dlloader.h` to downstream consumers.
- The generated `lt__argz.h` rule directly supports compilation of `lt__argz.c` and callers in `ltdl.c`.

## Risks
- Misconfigured `LTDLOPEN`, `LT_DLPREOPEN`, or loader library lists would break the bootstrap path that `lt_dlinit` expects.
- Because fallback portability sources live in `EXTRA_DIST` rather than unconditional source lists, configuration logic outside this file must correctly decide when to compile or include them.
- Include-path setup is dense and sensitive to in-tree layout; small path mistakes can break subpackage builds.

## Test/Build Signals
- `LTDL_VERSION_INFO = -version-info 10:5:3` is an ABI/versioning signal for the shared library.
- The comment about PIC objects for loader modules explains a non-obvious build invariant required by runtime preopening.
- Explicit clean rules for generated headers and libtool artifacts indicate common build-maintenance pain points.
