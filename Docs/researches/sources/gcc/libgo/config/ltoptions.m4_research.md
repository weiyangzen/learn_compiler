# Research: sources/gcc/libgo/config/ltoptions.m4

## Purpose

`ltoptions.m4` defines the libtool autoconf macros that parse and normalize option selections for `LT_INIT` and `LTDL_INIT`. Its job is to turn user-supplied option lists and legacy compatibility macros into concrete configure-time state such as `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_win32_dll`, and `pic_mode`. In the libtool pipeline this file is the option-policy layer that feeds configuration variables later embedded into generated scripts like `ltmain.sh`.

## Important APIs and Data Structures

- `_LT_MANGLE_OPTION` and `_LT_MANGLE_DEFUN` derive unique m4 symbol names from a macro name plus an option name. These generated names are the core lookup structure for option presence and option handlers.
- `_LT_SET_OPTION` records an option as set and dispatches to its registered handler if one exists; unknown options emit an m4 warning.
- `_LT_IF_OPTION`, `_LT_UNLESS_OPTIONS`, and `_LT_SET_OPTIONS` are the high-level control helpers. `_LT_SET_OPTIONS` iterates over a whitespace-normalized option list, applies handlers, then fills in defaults for `LT_INIT` option pairs when no explicit choice was supplied.
- `LT_OPTION_DEFINE` is the registration API used throughout the file to bind a macro/option pair to a block of m4/autoconf code.
- Major handler macros are `_LT_ENABLE_SHARED`, `_LT_ENABLE_STATIC`, `_LT_ENABLE_FAST_INSTALL`, and `_LT_WITH_PIC`. Each expands to `AC_ARG_ENABLE` or `AC_ARG_WITH` logic and then publishes the result via `_LT_DECL`.
- Data is carried mostly through m4 definitions and configure-shell variables rather than structured records. Notable variables include `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_win32_dll`, `pic_mode`, `_LTDL_MODE`, and `_LTDL_TYPE`.

## Control Flow

The file first defines generic option-handling helpers. When another libtool macro passes an option list into `_LT_SET_OPTIONS`, the list is normalized and iterated option by option. Each option is marked as present through a mangled m4 symbol, then conditionally dispatched to a previously registered handler macro.

For `LT_INIT`, `_LT_SET_OPTIONS` also runs defaulting logic after explicit options are processed. Boolean options such as `dlopen` and `win32-dll` are forced to `no` when absent, and mutually exclusive pairs are resolved by invoking the default handler if neither side was specified. That is how shared libraries, static libraries, PIC policy, and fast-install mode end up with deterministic defaults even when `LT_INIT` is called without options.

Each concrete option handler expands into ordinary autoconf checks and variable declarations:

- `dlopen` sets `enable_dlopen=yes`.
- `win32-dll` sets `enable_win32_dll=yes`, conditionally probes `as`, `dlltool`, and `objdump` for Windows-like hosts, and exports them with `_LT_DECL`.
- `shared` and `disable-shared` both route through `_LT_ENABLE_SHARED`, which parses `--enable-shared[=PKGS]` and computes package-selective enablement.
- `static` and `disable-static` use the analogous `_LT_ENABLE_STATIC`.
- `fast-install` and `disable-fast-install` use `_LT_ENABLE_FAST_INSTALL`.
- `pic-only` and `no-pic` use `_LT_WITH_PIC`, which maps into `--with-pic`.
- `LTDL_INIT` options set `_LTDL_MODE` (`nonrecursive`, `recursive`, `subproject`) and `_LTDL_TYPE` (`installable`, `convenience`) by plain m4 definition.

The file also provides compatibility entry points like `AC_ENABLE_SHARED`, `AC_DISABLE_STATIC`, `AC_LIBTOOL_DLOPEN`, `AC_LIBTOOL_WIN32_DLL`, and `AC_LIBTOOL_PICMODE`. These wrappers call `_LT_SET_OPTION` and emit `AC_DIAGNOSE([obsolete], ...)` messages so older configure inputs still work while steering consumers toward `LT_INIT(...)`.

## Dependencies

- This file depends on Autoconf and GNU m4 primitives such as `AC_DEFUN`, `AU_DEFUN`, `AC_ARG_ENABLE`, `AC_ARG_WITH`, `AC_CHECK_TOOL`, `AS_HELP_STRING`, `m4_define`, `m4_ifdef`, `m4_foreach`, `m4_split`, and `m4_normalize`.
- It also depends on libtool support macros defined elsewhere, especially `_LT_DECL`, which publishes configure-time variables into the generated libtool script and cached metadata.
- Host-sensitive branches rely on `AC_CANONICAL_HOST` being available for obsolete wrappers like `AC_LIBTOOL_WIN32_DLL`.
- The package-selective `--enable-*=` parsing depends on Autoconf variables such as `PACKAGE`, `PATH_SEPARATOR`, and the shell `IFS` discipline used in the generated `configure` script.

## Integration Points

- `LT_INIT` and `LTDL_INIT` consume this file’s macros during `aclocal`/`autoconf` expansion. The resulting configure script behavior determines the library-build policy for the `libgo` subtree.
- `_LT_DECL` calls bridge option parsing into downstream runtime artifacts by exporting variables that `ltmain.sh` and related generated libtool files later consume.
- The obsolete wrapper macros preserve compatibility with older `configure.ac` files, allowing legacy libtool call sites to map onto the newer option model without immediate source edits.
- The Windows DLL option path integrates configure-time tool discovery (`as`, `dlltool`, `objdump`) with later link-time behavior in libtool’s shell runtime.

## Risks

- This file is m4-heavy and side-effect driven. Small syntax mistakes can fail late during `autoconf` expansion or produce subtly malformed generated shell code rather than obvious compile errors.
- `_LT_SET_OPTIONS` relies on option-name mangling and implicit macro existence. Renaming an option or handler without updating both registration and lookup paths can silently degrade into warnings and wrong defaults.
- Package-selective `--enable-*=` parsing is shell-sensitive because it manipulates `IFS` and list separators. Regressions here would show up only in multi-package or non-default option usage.
- Compatibility wrappers intentionally preserve old behavior but can mask modern configuration intent. Removing or changing them may break downstream `configure.ac` files that still use obsolete entry points.
- `win32-dll` has host-specific side effects and tool checks; changing it can disrupt Windows and Cygwin builds without affecting Unix hosts.

## Test and Build Signals

- The primary validation signal is successful `autoconf` expansion with no unexpected m4 warnings, especially around unknown libtool options.
- Configure output should expose the expected `--enable-shared`, `--enable-static`, `--enable-fast-install`, and `--with-pic` flags via generated help text, showing that the handlers expanded correctly.
- Generated libtool/configure artifacts should reflect chosen defaults: `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_win32_dll`, and `pic_mode` should propagate into subsequent libtool script state.
- Obsolete wrapper usage should still function but emit diagnostics, which is an intentional compatibility signal rather than a failure.
- There are no direct tests in this file; correctness is observed indirectly through configure behavior, generated script contents, and downstream libtool build mode selection.
