# Research: sources/gcc/libgfortran/m4/specific.m4

## Purpose
- Generates elemental Fortran wrapper functions for one-argument specific intrinsic procedures across scalar kinds.

## Important APIs/Data Structures
- Derives `atype_code`, `atype_kind`, `atype_name`, `rtype_name`, `function_name`, `type`, `needed`, `prefix`, and `NEEDED` from the current source filename.
- Includes `head.m4`, `config.h`, `kinds.inc`, and `c99_protos.inc`.
- Emits wrappers for intrinsics such as `abs`, `aimag`, `conjg`, and other one-argument specifics while guarding on available libm entry points.

## Control Flow
- All branching occurs in m4 and CPP: filename-derived metadata selects the argument/result types and any required math-function guards.
- The emitted Fortran function body is simple: declare the argument and return type, then assign `function_name = name(parm)`.

## Dependencies
- Depends on GNU m4, generated configuration headers, and consistent filename naming for the specific being emitted.
- Uses `c99_protos.inc` and `HAVE_*` macros to gate wrappers requiring external math functions.

## Integration Points
- Complements `specific2.m4` and `misc_specifics.m4` to build libgfortran’s bank of named specific intrinsic entry points.
- The emitted symbol naming scheme `_gfortran_specific__*` is part of the runtime/frontend integration surface.

## Risks
- The filename-driven metadata is dense and special-cases kinds 16 and 17, making it easy to misgenerate wrappers for long-double/float128 targets.
- Incorrect `needed` or `prefix` logic could compile wrappers that call unavailable libm functions or omit required ones.

## Test/Build Signals
- Successful generation and compilation of emitted Fortran sources across several type families is the primary signal.
- Cross-target testing matters because much of the file exists to normalize target-specific math-function availability.
