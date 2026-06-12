# Research: sources/libtool/m4/ltdl.m4

## Purpose
This file is the main autoconf integration layer for `libltdl`. It lets a project choose bundled vs installable ltdl, configures include/library paths, and probes platform-specific dynamic loading behavior needed by runtime module support.

## Important APIs/Data Structures
- User-facing macros: `LT_CONFIG_LTDL_DIR`, `LTDL_CONVENIENCE`, `LTDL_INSTALLABLE`, `LTDL_INIT`.
- Setup/probe macros: `_LTDL_SETUP`, `LT_SYS_DLOPEN_DEPLIBS`, `LT_SYS_MODULE_EXT`, `LT_SYS_MODULE_PATH`, `LT_SYS_DLSEARCH_PATH`, `LT_LIB_DLLOAD`, `LT_SYS_SYMBOL_USCORE`, `LT_FUNC_DLSYM_USCORE`.
- Exported substitutions include `LIBLTDL`, `LTDLDEPS`, `LTDLINCL`, `INCLTDL`, `LT_CONFIG_H`, `LTDLOPEN`, `LT_DLLOADERS`, `LIBADD_DL`, and related loader-specific additions.

## Control Flow
- `LTDL_INIT` dispatches option modes, parses `--with-included-ltdl`, `--with-ltdl-include`, and `--with-ltdl-lib`, then selects convenience or installable behavior.
- `_LTDL_SETUP` pulls in all required runtime-loader probes through `AC_REQUIRE`.
- Platform caches then determine module suffixes, search-path variables, default loader search paths, available loader backends, symbol underscore policy, and whether `dlopen` pulls dependent libraries.
- The file finishes by exporting substitutions and automake conditionals for downstream make logic.

## Dependencies
- Heavily depends on autoconf, automake, and libtool macro machinery.
- Depends on `LT_FUNC_ARGZ` from `ltargz.m4` and option state from `ltoptions.m4`.
- Uses host triples and compiler/linker behavior to drive loader decisions.

## Integration Points
- Central entry point for projects embedding or linking `libltdl`.
- Feeds generated variables and `AM_CONDITIONAL` flags into `Makefile.am` logic.
- Bridges between portable configure-time decisions and runtime loader implementation selection.

## Risks
- Large host-specific case logic is hard to validate and can age badly as loader behavior changes.
- Wrong convenience/installable mode can produce duplicate or missing ltdl linkage.
- Cached probe results make debugging subtle loader failures harder after environment changes.

## Test/Build Signals
- Build signals are the populated `LIBLTDL`/`LTDLDEPS`/`LTDLINCL` substitutions and `INSTALL_LTDL` or `CONVENIENCE_LTDL` conditionals.
- Loader capability probes appear through cached `libltdl_cv_*` and `lt_cv_*` results and through non-empty `LT_DLLOADERS`/`LIBADD_*` variables.
