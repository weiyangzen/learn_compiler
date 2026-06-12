# Research: sources/gcc/libgfortran/ieee/ieee_helper.c

## Purpose
This file provides small C helpers for the Fortran IEEE modules. It classifies floating-point values into Fortran IEEE categories, synthesizes representative values for those categories, and preserves/restores floating-point exception state across IEEE procedure boundaries.

## Important APIs/Data Structures
The exported helpers are `ieee_class_helper_{4,8,10,16}`, `ieee_value_helper_{4,8,10,16}`, `ieee_procedure_entry`, and `ieee_procedure_exit`. The code relies on IEEE category constants such as `IEEE_SIGNALING_NAN` and runtime FPU helpers like `get_fpu_state`, `set_fpu_state`, and `set_fpu_except_flags`.

## Control Flow
`CLASSMACRO` uses builtins like `__builtin_fpclassify`, `__builtin_signbit`, and `__builtin_issignaling` to map native values to the Fortran IEEE enum space, including negative zero and signaling NaN distinctions. `VALUEMACRO` performs the inverse mapping by constructing canonical infinities, zeros, normals, denormals, and NaNs. Procedure entry saves the FPU state and clears current flags; procedure exit captures flags raised during execution, restores the saved state, and re-raises the new flags.

## Dependencies
The file depends on `libgfortran.h`, compiler builtins for classification and value construction, and target-specific FPU state hooks supplied elsewhere in libgfortran. Availability of 10-byte and 16-byte routines is target gated.

## Integration Points
These helpers sit under the higher-level Fortran IEEE intrinsic modules. Front-end generated calls can treat them as a stable ABI for mapping between Fortran IEEE semantics and the platform floating-point environment.

## Risks
The code assumes compiler builtins accurately expose signaling NaNs and signed zero on the target. Portability risk is concentrated in extended precision kinds and in the FPU save/restore hooks, where mismatches could lose exception state or classify values differently from the Fortran standard intent.

## Test/Build Signals
Build signals are the `HAVE_GFC_REAL_*` feature macros and successful linkage against FPU state helpers. Good runtime coverage would include each IEEE class, especially signed zero, denormals, signaling NaNs, and exception flag preservation across entry/exit.
