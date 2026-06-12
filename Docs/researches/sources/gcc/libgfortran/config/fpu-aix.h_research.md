# Research: sources/gcc/libgfortran/config/fpu-aix.h

## Purpose
This header provides the AIX-specific floating-point environment backend for `libgfortran`. It connects the runtime's generic `GFC_FPE_*` interface to AIX trap control, exception status, rounding mode, and saved environment APIs.

## Important APIs/Data Structures
- It conditionally includes `<fptrap.h>`, `<fpxcp.h>`, and `<fenv.h>` depending on configure probes.
- The implementation uses AIX types and functions such as `fptrap_t`, `fp_enable`, `fp_disable`, `fp_is_enabled`, `fp_any_xcp`, `fp_invalid_op`, `fp_divbyzero`, `fp_overflow`, `fp_underflow`, `fp_inexact`, `fp_clr_flag`, `fp_set_flag`, `fegetround`, and `fesetround`.
- `fenv_t` is the saved-state representation used by `get_fpu_state()` and `set_fpu_state()`.
- The backend exposes support-query functions for flags, traps, rounding, and underflow control in addition to the normal trap/flag/rounding/state operations.

## Control Flow
- `set_fpu()` warns for every requested option that is unavailable on the current AIX headers, with denormal support always treated as unsupported, then calls `set_fpu_trap_exceptions(options.fpe, 0)`.
- `set_fpu_trap_exceptions()` maps `GFC_FPE_*` values into available `TRP_*` bits, enables synchronous trap mode via `fp_trap(FP_TRAP_SYNC)`, then applies `fp_enable` and `fp_disable`.
- `get_fpu_trap_exceptions()` queries each supported `TRP_*` bit with `fp_is_enabled` and reconstructs the libgfortran bitmask.
- `get_fpu_except_flags()` checks whether any exception has occurred with `fp_any_xcp()` and then inspects individual conditions through `fp_invalid_op`, `fp_divbyzero`, `fp_overflow`, `fp_underflow`, and `fp_inexact`.
- `set_fpu_except_flags()` translates runtime bits into `FP_*` flag constants and updates the hardware state through `fp_clr_flag` and `fp_set_flag`.
- Rounding mode getters/setters translate between libgfortran values and whatever `FE_*` values are available, including optional `FE_TONEARESTFROMZERO` support for `GFC_FPE_AWAY`.
- `get_fpu_state()` and `set_fpu_state()` forward directly to `fegetenv` and `fesetenv`.
- Underflow control is unimplemented: support query returns `0`, getter returns `0`, and setter is a no-op.

## Dependencies
- Build behavior depends on configure macros such as `HAVE_FPTRAP_H`, `HAVE_FPXCP_H`, and `HAVE_FENV_H`.
- Feature availability depends on header-provided symbols like `TRP_INVALID`, `FP_INVALID`, `FE_TONEAREST`, and `FE_TONEARESTFROMZERO`.
- Uses runtime globals/macros `options.fpe`, `GFC_FPE_*`, `GFC_FPE_STATE_BUFFER_SIZE`, and `estr_write`.

## Integration Points
- This file is selected as the platform backend when libgfortran is built for AIX targets with the corresponding trap/environment APIs.
- The support-query functions are important because AIX capability varies by available macros; higher layers must ask this backend what is actually supported before promising a feature.
- Saved state uses standard `fenv_t`, so it plugs into the runtime's generic FPU state buffer mechanism.

## Risks
- Capability is fragmented behind many `#ifdef`s. Two AIX builds with different headers can expose materially different trap and rounding support.
- Denormal handling is entirely unsupported here, so code that expects denormal flags or traps will be downgraded to warnings/no-ops.
- `support_fpu_flag()` and similar functions are written as `if`/`else if` chains, which implies they are meant to receive single feature bits rather than arbitrary combined masks.

## Test/Build Signals
- `_Static_assert` verifies that `fenv_t` fits in `GFC_FPE_STATE_BUFFER_SIZE`.
- Configure-time probes (`HAVE_*`) and header symbol presence (`TRP_*`, `FP_*`, `FE_*`) are the main build signals for feature coverage.
- There are no embedded tests; expected validation comes from successful AIX builds plus runtime exercises of trap enablement, rounding changes, and state save/restore.
