# Research: sources/gcc/libphobos/acinclude.m4

## Purpose
This file is a thin aggregation layer that pulls the libphobos-specific M4 macro sources into the local Autoconf environment. It does not define macros itself; it defines the macro import set that will later be folded into `aclocal.m4`.

## Important APIs/Data Structures
- The entire substantive surface is a list of `m4_include(...)` directives:
  - `m4/gcc_support.m4`
  - `m4/autoconf.m4`
  - `m4/libtool.m4`
  - `m4/gdc.m4`
  - `m4/druntime.m4`
  - `m4/druntime/cpu.m4`
  - `m4/druntime/os.m4`
  - `m4/druntime/libraries.m4`

## Control Flow
- There is no runtime control flow in the shell/build sense.
- Macro expansion control flow is inclusion-only: when `acinclude.m4` is consumed by `aclocal`, it textual-includes the listed M4 files, making their definitions available to `configure.ac` and to generated `aclocal.m4`.

## Dependencies
- Depends entirely on the existence of the listed M4 files under `sources/gcc/libphobos/m4/...`.
- Is itself included into the generated `aclocal.m4`.

## Integration Points
- Forms the bridge between local libphobos macro libraries and the generated Autoconf environment.
- The selected includes indicate the configure system depends on GCC support macros, libtool support, GDC compiler checks, and druntime CPU/OS/library detection logic.

## Risks
- Because the file only aggregates includes, any missing or renamed included file will break configure generation rather than ordinary compilation.
- The correctness of configure behavior is highly sensitive to include ordering if upstream macros have hidden dependencies.

## Test/Build Signals
- This file is a configure-generation signal rather than a runtime one. Validation means running `aclocal`/`autoconf` successfully and ensuring downstream `aclocal.m4` contains the expected macro set.
- The included druntime CPU/OS/library macro paths highlight likely configuration feature axes to cover in platform build testing.
