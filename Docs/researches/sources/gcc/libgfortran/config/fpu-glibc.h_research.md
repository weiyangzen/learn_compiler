# Research: sources/gcc/libgfortran/config/fpu-glibc.h

## Purpose
This header implements the GNU libc floating-point backend for `libgfortran`. It uses glibc's nonstandard exception-mask APIs (`feenableexcept`, `fedisableexcept`, `fegetexcept`) together with standard `fenv` functions to expose trap control, exception flags, rounding mode, saved environment handling, and alpha-specific underflow control.

## Important APIs/Data Structures
- The backend depends on `<fenv.h>` and glibc-specific functions `feenableexcept`, `fedisableexcept`, and `fegetexcept`.
- `fenv_t` is the saved-state container used by `get_fpu_state()` and `set_fpu_state()`.
- Exported functions cover trap mask set/query, `set_fpu()`, exception flag set/query, feature support queries, rounding mode set/query, saved state set/query, and optional underflow-mode control.
- Conditional support is driven by macros such as `FE_INVALID`, `FE_DENORMAL`, `FE_DIVBYZERO`, `FE_OVERFLOW`, `FE_UNDERFLOW`, `FE_INEXACT`, `FE_TONEARESTFROMZERO`, and the alpha-only `FE_MAP_UMZ`.

## Control Flow
- `set_fpu()` emits warnings for any requested feature whose `FE_*` macro is absent on the current glibc target, then calls `set_fpu_trap_exceptions(options.fpe, 0)`.
- `set_fpu_trap_exceptions()` maps `GFC_FPE_*` bits into glibc exception constants, clears all pending exception flags with `feclearexcept(FE_ALL_EXCEPT)`, then enables and disables masks through `feenableexcept` and `fedisableexcept`.
- `get_fpu_trap_exceptions()` reads the current enabled exception mask via `fegetexcept()` and converts it back to libgfortran bits.
- `get_fpu_except_flags()` and `set_fpu_except_flags()` use `fetestexcept`, `feclearexcept`, and `feraiseexcept` to expose sticky flag behavior.
- Rounding mode getters/setters translate between libgfortran enums and the available `FE_*` constants, optionally supporting `GFC_FPE_AWAY` if `FE_TONEARESTFROMZERO` exists.
- `get_fpu_state()` and `set_fpu_state()` simply forward to `fegetenv` and `fesetenv`.
- Underflow mode support is conditionally compiled for alpha with `FE_MAP_UMZ` and `__ieee_get_fp_control()` / `__ieee_set_fp_control()`. All other targets report no underflow-control support.

## Dependencies
- Requires glibc-provided `fenv.h` extensions rather than plain C99 alone.
- Uses runtime globals/macros `options.fpe`, `GFC_FPE_*`, `GFC_FPE_STATE_BUFFER_SIZE`, and `estr_write`.
- Relies on platform preprocessor symbols such as `__alpha__` for the underflow-control path.

## Integration Points
- This backend is the default choice on glibc targets where fine-grained trap control is available through `fenv.h`.
- The `support_fpu_*` functions allow upper layers to expose only the subset of exception, rounding, and underflow functionality that the current glibc target actually provides.
- Saved-state support through `fenv_t` aligns with the generic runtime buffer interface used by higher-level IEEE routines.

## Risks
- Feature coverage is target-dependent even under glibc. For example, `FE_DENORMAL` is noted as uncommon and underflow control is alpha-only.
- `support_fpu_flag()` and `support_fpu_rounding_mode()` assume callers ask about one feature at a time; combined masks are not the intended usage pattern.
- Behavior depends on glibc extensions, so portability to non-glibc libc implementations is intentionally not provided by this file.

## Test/Build Signals
- `_Static_assert` checks that `fenv_t` fits inside `GFC_FPE_STATE_BUFFER_SIZE`.
- Build-time signals come from `FE_*` macro presence and, for underflow control, `__alpha__` plus `FE_MAP_UMZ`.
- There are no embedded tests; likely validation points are successful compilation against glibc, trap-mask round trips through `fegetexcept`, and state/rounding save-restore behavior at runtime.
