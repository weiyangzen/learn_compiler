# Research: sources/gcc/libgfortran/mk-kinds-h.sh

## Purpose
- Probes the configured Fortran compiler to generate C typedef and feature-macro definitions for supported integer, logical, real, and complex kinds.

## Important APIs/Data Structures
- Shell inputs: `int_kinds`, `real_kinds`, `compile`, and `use_iec_60559`.
- Emits typedefs like `GFC_INTEGER_<k>`, `GFC_UINTEGER_<k>`, `GFC_REAL_<k>`, `GFC_COMPLEX_<k>` plus feature macros and numeric constants such as `GFC_REAL_<k>_HUGE`.
- Uses temporary Fortran files and parse-tree dumps to discover `c_long_double`, `huge`, `tiny`, `digits`, and `radix`.

## Control Flow
- Validates arguments, then iterates integer kinds, compiling a probe program for each supported kind and emitting integer/logical typedefs.
- Determines the compiler’s `c_long_double` kind to disambiguate kind-16 `long double` versus `_Float128`.
- Iterates real kinds, probes numeric properties, and prints the corresponding C typedefs and macros before including `kinds-override.h`.

## Dependencies
- Depends on a working Fortran compiler command passed in `compile`, shell utilities such as `grep`, `sed`, and `expr`, and `iso_c_binding` support in the compiler.
- Assumes temporary-file creation in the current directory is permitted.

## Integration Points
- Produces generated header content consumed by libgfortran configuration/build steps.
- Feeds the feature-macro ecosystem used later by generated m4 expansions and runtime code.

## Risks
- The probing strategy relies on parse-tree dump formatting, which is compiler-specific and could break if output changes.
- Kind-16 disambiguation is target-sensitive and central to float128 versus long-double behavior.
- Temporary-file cleanup is manual; interrupted runs can leave stale files behind.

## Test/Build Signals
- Successful script execution is itself a build signal because many downstream `HAVE_GFC_*` guards depend on its output.
- Cross-target validation is important for kind-16 and IEC 60559 paths, where emitted macros materially change later compilation.
