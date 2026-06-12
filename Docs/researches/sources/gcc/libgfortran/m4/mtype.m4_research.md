# Research: sources/gcc/libgfortran/m4/mtype.m4

## Purpose
- Provides m4 helpers for real/complex kind-dependent math function naming and capability checks.

## Important APIs/Data Structures
- Defines `kind`, `complex_type`, `real_type`, `q`, `Q`, `hasmathfunc`, and `mathfunc_macro`.
- Maps filename-derived kinds to libm suffix conventions such as `f`, empty suffix, `l`, or special handling for kind 17/float128.
- Encodes `HAVE_*` preprocessor probe construction for math functions.

## Control Flow
- Everything happens at m4 expansion time: the macros branch on `kind` to choose feature tests and emitted math wrapper names.
- `hasmathfunc` produces preprocessor expressions, not runtime tests.

## Dependencies
- Depends on the current m4 `file` name conforming to the expected `_.<kind>.c` pattern.
- Used by other templates that need portable access to `sqrt`, `fabs`, and related libm routines.

## Integration Points
- Consumed by files such as `norm2.m4` and other math-heavy intrinsic generators.
- Helps bridge libgfortran’s internal kind system to target-dependent C math library naming.

## Risks
- Kind-to-suffix mapping is tightly coupled to platform ABI conventions, especially around kind 16/17 real support.
- Because the output is just m4 text, incorrect conditions may compile but gate the wrong math functions.

## Test/Build Signals
- Build-time presence or absence of generated `HAVE_*` guards is the primary signal.
- Cross-target compilation is especially important because this file exists to abstract target math-function differences.
