# Research: sources/gcc/libgfortran/config/fpu-sysv.h

## Purpose
This header implements the SysV-style floating-point backend for platforms that expose `fpgetmask`, `fpsetmask`, `fpgetsticky`, and `fpsetround` rather than glibc or another more specialized interface. It adapts that family of APIs to libgfortran trap control, sticky flag access, rounding control, and saved-state management.

## Important APIs/Data Structures
- Preprocessor alias blocks normalize API naming differences across BSD/Solaris variants by defining `FP_EXCEPT_TYPE`, `FP_RND_TYPE`, and `FPSETSTICKY`. If the required platform probes are absent, the file intentionally fails compilation with `choke me`.
- The implementation depends on platform functions such as `fpgetmask`, `fpsetmask`, `fpgetsticky`, `fpsetsticky`/`fpresetsticky`, `fpgetround`, and `fpsetround`.
- `fpu_state_t` is the saved-state structure containing `mask`, `sticky`, and `round`.
- Exported functions cover trap set/query, exception-flag set/query, support queries, rounding mode set/query, state save/restore, and underflow-control stubs.

## Control Flow
- `set_fpu()` warns for each requested exception class whose `FP_X_*` macro is unavailable, then applies `options.fpe` through `set_fpu_trap_exceptions`.
- `set_fpu_trap_exceptions()` starts from `fpgetmask()`, toggles per-exception bits such as `FP_X_INV`, `FP_X_DNML`, `FP_X_DZ`, `FP_X_OFL`, `FP_X_UFL`, and `FP_X_IMP`, then commits the new mask with `fpsetmask()`.
- `get_fpu_trap_exceptions()` reads the current mask and reconstructs the libgfortran trap-bit result.
- `get_fpu_except_flags()` reads sticky bits from `fpgetsticky()` and maps them back to `GFC_FPE_*`.
- `set_fpu_except_flags()` edits the sticky mask in place and writes it back with `FPSETSTICKY`.
- Rounding mode getters/setters translate between `FP_RN`, `FP_RP`, `FP_RM`, `FP_RZ` and the corresponding libgfortran enums.
- `get_fpu_state()` snapshots the current mask, sticky flags, and rounding mode into `fpu_state_t`; `set_fpu_state()` restores those three fields.
- Underflow control is unsupported and represented by constant `0`/no-op functions.

## Dependencies
- Requires configure probes such as `HAVE_FP_EXCEPT`, `HAVE_FP_EXCEPT_T`, `HAVE_FP_RND`, `HAVE_FP_RND_T`, `HAVE_FPSETSTICKY`, and `HAVE_FPRESETSTICKY`.
- Depends on runtime globals/macros `options.fpe`, `GFC_FPE_*`, `GFC_FPE_STATE_BUFFER_SIZE`, and `estr_write`.
- Feature-level support depends on platform macros like `FP_X_INV`, `FP_X_DNML`, `FP_X_DZ`, `FP_X_OFL`, `FP_X_UFL`, and `FP_X_IMP`.

## Integration Points
- This backend exists to bridge multiple SysV/BSD/Solaris floating-point API dialects into the single libgfortran FPE control contract.
- The support-query functions let higher layers adapt to per-platform capability differences without knowing the native `FP_X_*` names.
- `fpu_state_t` provides a stable serialized image for the runtime's generic save/restore buffer handling.

## Risks
- The file relies heavily on configure-time feature probes. Missing or incorrect probe results cause either compile failure (`choke me`) or silent loss of feature support.
- Capability varies by platform macro set, especially for denormal and inexact handling.
- `support_fpu_flag()` is written as an `if`/`else if` chain, which implies single-flag queries rather than arbitrary combined masks.
- Underflow control is entirely unsupported despite the richer state support elsewhere in the file.

## Test/Build Signals
- `_Static_assert` ensures `fpu_state_t` fits into `GFC_FPE_STATE_BUFFER_SIZE`.
- The preprocessor alias blocks are the main build signal: if the target does not present one of the expected SysV/BSD/Solaris API shapes, the build fails immediately.
- There are no file-local tests; likely runtime validation points are trap-mask round trips, sticky-flag updates, and state snapshot/restore on supported SysV-family targets.
