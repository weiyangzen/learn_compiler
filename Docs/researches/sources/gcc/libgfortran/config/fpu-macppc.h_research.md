# Research: sources/gcc/libgfortran/config/fpu-macppc.h

## Purpose
This header implements floating-point control for PowerPC on macOS without depending on Apple `libm`. It recreates the needed `fenv`-style operations directly from PowerPC floating-point status/control register bit layouts and compiler builtins, then layers the standard libgfortran trap/flag/rounding/state hooks on top.

## Important APIs/Data Structures
- The file defines raw PowerPC exception, invalid-subclass, rounding, and summary-bit masks such as `FE_INVALID`, `FE_ALL_EXCEPT`, `FE_ALL_INVALID`, `FE_ALL_RND`, `FE_SET_FX`, and `SET_INVALID`.
- `typedef unsigned int fenv_t` and `typedef unsigned int fexcept_t` model the local environment and exception types.
- `hexdouble` is a union used to reinterpret the `double` value returned by `__builtin_mffs()` so the low 32 bits can be edited before writing back with `__builtin_mtfsf()`.
- A local suite of inline `fe*` helpers is implemented in this header: `fegetexcept`, `feclearexcept`, `feraiseexcept`, `fetestexcept`, `feenableexcept`, `fedisableexcept`, `fegetround`, `fesetround`, `fegetenv`, and `fesetenv`.
- Exported libgfortran hooks cover traps, flags, saved state, rounding modes, and support queries.

## Control Flow
- The inline `fe*` helpers perform the low-level register work. They read the floating-point status/control register with `__builtin_mffs()`, mask or set bits in `hexdouble.i.lo`, and write the updated value back with `__builtin_mtfsf()`.
- `set_fpu()` warns that denormal operand exceptions are unsupported, then configures trap enables via `set_fpu_trap_exceptions(options.fpe, 0)`.
- `set_fpu_trap_exceptions()` maps `GFC_FPE_*` bits into the PowerPC exception mask layout, clears pending exceptions with `feclearexcept(FE_ALL_EXCEPT)`, and updates enabled traps through `feenableexcept` and `fedisableexcept`.
- `get_fpu_trap_exceptions()`, `get_fpu_except_flags()`, and `set_fpu_except_flags()` translate between runtime exception bits and the PowerPC register representation, using the local `fe*` helpers rather than libc.
- `get_fpu_state()` and `set_fpu_state()` expose the raw `fenv_t` value as the persisted environment image.
- Rounding mode getters/setters translate the low two rounding-control bits to and from libgfortran values.
- Underflow control is explicitly unsupported: support query returns `0`, getter returns `0`, and setter does nothing.

## Dependencies
- Uses PowerPC-specific builtins `__builtin_mffs()` and `__builtin_mtfsf()`.
- Depends on runtime globals/macros `options.fpe`, `GFC_FPE_*`, and `GFC_FPE_STATE_BUFFER_SIZE`.
- Avoids linking to Apple `libm` on purpose, as noted in the file comments.

## Integration Points
- This file replaces libc `fenv` support for the macOS PowerPC configuration while still presenting the same libgfortran backend API used by the rest of the runtime.
- The local `fe*` helpers are internal infrastructure for the exported `get_fpu_*` and `set_fpu_*` functions, so higher layers remain architecture-agnostic.
- Saved state is a single `fenv_t`, fitting the generic runtime state-buffer interface.

## Risks
- The implementation hardcodes register bit layouts and even documents disagreements across libc variants about what belongs in `FE_ALL_INVALID`. That makes the backend ABI-sensitive and maintenance-sensitive.
- Denormal operand handling is unsupported, so user requests for that feature are downgraded to warnings.
- Manual environment reconstruction through `hexdouble` and compiler builtins is less obviously portable than using a vendor `fenv` implementation, and mistakes here would affect every trap/flag/rounding operation.

## Test/Build Signals
- `_Static_assert` validates that `fenv_t` fits within `GFC_FPE_STATE_BUFFER_SIZE`.
- Successful compilation requires PowerPC builtin support, which is a strong architecture build signal.
- There are no self-tests in the file; likely validation would come from exercising the inline `fe*` primitives indirectly through trap, flag, and rounding operations on macOS PowerPC builds.
