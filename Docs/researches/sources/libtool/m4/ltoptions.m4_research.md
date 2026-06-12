# Research: sources/libtool/m4/ltoptions.m4

## Purpose
This file implements libtool’s option-definition and option-dispatch layer. It turns `LT_INIT(...)` and `LTDL_INIT(...)` option lists into concrete configure-time behavior for shared/static libraries, fast-install, PIC mode, AIX soname policy, Win32 DLL support, and ltdl modes.

## Important APIs/Data Structures
- Core meta-macros: `_LT_MANGLE_OPTION`, `_LT_SET_OPTION`, `_LT_IF_OPTION`, `_LT_UNLESS_OPTIONS`, `_LT_SET_OPTIONS`, `_LT_MANGLE_DEFUN`, `LT_OPTION_DEFINE`.
- Compatibility entry points: `AC_ENABLE_SHARED`, `AC_DISABLE_SHARED`, `AC_ENABLE_STATIC`, `AC_DISABLE_STATIC`, and related `AU_DEFUN` aliases.
- Option handlers such as `_LT_ENABLE_SHARED`, `_LT_ENABLE_STATIC`, `_LT_ENABLE_FAST_INSTALL`, `_LT_WITH_AIX_SONAME`, `_LT_WITH_PIC`, `_LT_ENABLE_CXX_STDLIB`.

## Control Flow
- `LT_OPTION_DEFINE` registers code blocks under a normalized option name.
- `_LT_SET_OPTIONS` splits the user option list and invokes the matching handler macros.
- Individual handlers parse `AC_ARG_ENABLE` values, normalize defaults, and set libtool state such as `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, or `aix_soname`.
- Separate option sets exist for `LT_INIT` and `LTDL_INIT`, so runtime-loader mode and core library mode are resolved independently.

## Dependencies
- Requires m4 list/string manipulation and autoconf option parsing.
- Feeds state into later libtool/libltdl macros in other `m4` files.
- Host information is consulted for options like Win32 DLL and AIX soname handling.

## Integration Points
- This is the policy layer beneath `LT_INIT(...)` and `LTDL_INIT(...)`.
- Projects indirectly depend on it whenever they pass libtool options in `configure.ac`.
- Older macro names are preserved through `AU_DEFUN`, which reduces breakage in legacy build scripts.

## Risks
- Errors in option normalization can silently flip default build modes across all targets.
- Backward-compatibility aliases widen the surface area for ambiguous or duplicate settings.
- Host-conditional branches, especially AIX and Windows cases, are easy to regress without platform coverage.

## Test/Build Signals
- Signals show up as configure variables like `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, and ltdl mode/type selections.
- Autoconf warnings or invalid-value failures are the main negative-path signal when option parsing breaks.
