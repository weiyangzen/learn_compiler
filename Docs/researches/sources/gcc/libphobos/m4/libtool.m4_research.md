# Research: sources/gcc/libphobos/m4/libtool.m4

## Purpose
This file adds minimal Libtool integration for the D language so shared/static runtime libraries can be built through Libtool using GDC.

## Important APIs/data structures
- Macro: `_LT_LANG_D_CONFIG([TAG])`.
- Libtool variables configured for the D tag: compiler, linker, object extension, archive behavior, PIC handling, and shared-library linker settings.

## Control flow
- Requires `AC_PROG_GDC`, temporarily switches Autoconf/Libtool state to a D-language perspective, seeds simple compile/link test programs, and maps `GDC`/`GDCFLAGS` into the Libtool `CC`/`CFLAGS` expectations.
- Runs the standard Libtool compiler and linker capability macros (`_LT_COMPILER_PIC`, `_LT_LINKER_SHLIBS`, etc.) and then restores prior language/compiler state.

## Dependencies
- Depends on Libtool internals and the D-language support macros defined elsewhere.
- Requires GDC to behave similarly enough to GCC for Libtool’s compiler tests.

## Integration points
- Enables `LT_LANG([D])` usage in `configure.ac`.
- Underpins `libgdruntime.la` and `libgphobos.la` shared-library builds.

## Risks
- The file explicitly adapts Libtool’s C/GCC assumptions to D; changes in Libtool internals or GDC behavior can break this fragile interface.
- It assumes libc linkage behavior that may not hold for historically unusual D toolchains, though the comment notes GDC’s era simplifies that.

## Test/build signals
- Shared-library support for D in this tree depends on this macro working; failures usually surface as libtool configure or link-rule breakage.
- Presence of `archive_cmds_need_lc=no` is a concrete signal that the D runtime is expected to link libc implicitly through GDC.
