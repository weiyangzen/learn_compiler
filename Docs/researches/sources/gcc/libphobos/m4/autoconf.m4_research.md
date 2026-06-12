# Research: sources/gcc/libphobos/m4/autoconf.m4

## Purpose
This macro file adds minimal Autoconf language support for D so `configure.ac` can compile, link, and probe D code with GDC.

## Important APIs/data structures
- Language definitions/macros: `AC_LANG_DEFINE([D], ...)`, `AC_LANG_PROGRAM(D)`, `_AC_LANG_IO_PROGRAM(D)`, `AC_LANG_CALL(D)`, `AC_LANG_FUNC_LINK_TRY(D)`, `AC_LANG_BOOL_COMPILE_TRY(D)`, `AC_LANG_INT_SAVE(D)`.
- Compiler discovery macro: `AC_PROG_GDC`.
- Build variables established for D probes: `ac_ext`, `ac_compile`, `ac_link`, `GDC`, `GDCFLAGS`.

## Control flow
- Registers D as an Autoconf language with compile and link command templates based on GDC.
- Provides canned source templates for compile/link/function/library tests.
- `AC_PROG_GDC` searches for an appropriate `gdc`, logs compiler version output, and triggers executable/object suffix probing.

## Dependencies
- Depends on Autoconf internals and naming conventions for language hooks.
- Requires the external GDC compiler to exist and be usable.

## Integration points
- Used by `configure.ac` and higher-level druntime macros whenever a feature probe needs to compile or link D code.
- Also feeds Libtool’s D-language integration through a consistent compiler variable contract.

## Risks
- This is intentionally “minimal” support, so unusual D-language probe needs may not map cleanly onto Autoconf expectations.
- If GDC command-line behavior changes, the hardcoded compile/link templates may need maintenance.

## Test/build signals
- Successful `AC_PROG_GDC` detection is the foundational build signal for the entire D runtime/library tree.
- The existence of D-specific `AC_SEARCH_LIBS`/compile templates shows configuration relies on real D-language probes, not only C probes.
