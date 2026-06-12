# Research: sources/gcc/libgfortran/config/fpu-aarch64.h

## Purpose
This header implements the AArch64 floating-point environment backend for `libgfortran`. It manages trap enables, exception flags, rounding mode, saved FP state, and flush-to-zero underflow mode through `FPCR` and `FPSR` register access builtins.

## Important APIs/Data Structures
- Macro definitions describe the register layout: `FPCR_RM_MASK`, `FE_TONEAREST`, `FE_UPWARD`, `FE_DOWNWARD`, `FE_TOWARDZERO`, `FE_MAP_FZ`, per-exception bits, `FE_ALL_EXCEPT`, and `FE_EXCEPT_SHIFT`.
- `struct fenv` is a compact state container containing `__fpcr` and `__fpsr`.
- Exported functions include `set_fpu`, `set_fpu_trap_exceptions`, `get_fpu_trap_exceptions`, exception-flag getters/setters, state save/restore, rounding mode support, and underflow-mode support queries.

## Control Flow
- `set_fpu()` emits a warning if `GFC_FPE_DENORMAL` is requested because the backend does not support a denormal operand exception, then delegates to `set_fpu_trap_exceptions(options.fpe, 0)`.
- `set_fpu_trap_exceptions()` maps `GFC_FPE_*` trap bits into AArch64 exception-enable bits, clears stalled exception flags by rewriting `FPSR`, and updates the `FPCR` exception-enable field only when the new value differs from the old one.
- `get_fpu_trap_exceptions()` reads `FPCR`, extracts the exception-enable field, and translates the architecture bits back to `GFC_FPE_*`.
- `get_fpu_except_flags()` and `set_fpu_except_flags()` read/modify `FPSR` to expose sticky flags to the rest of the runtime.
- `get_fpu_state()` and `set_fpu_state()` serialize and restore the raw `FPCR`/`FPSR` pair using compiler builtins.
- `get_fpu_rounding_mode()` masks the rounding field in `FPCR`, while `set_fpu_rounding_mode()` computes an XOR delta and only rewrites `FPCR` if the requested mode differs.
- Underflow control uses `FE_MAP_FZ` in `FPCR`. `support_fpu_underflow_control()` allows only kinds 4 and 8, `get_fpu_underflow_mode()` reports abrupt vs gradual underflow, and `set_fpu_underflow_mode()` toggles the flush-to-zero bit.

## Dependencies
- Relies on GCC AArch64 builtins: `__builtin_aarch64_get_fpcr`, `__builtin_aarch64_set_fpcr`, `__builtin_aarch64_get_fpsr`, and `__builtin_aarch64_set_fpsr`.
- Uses runtime globals/macros `options.fpe`, `GFC_FPE_*`, and `GFC_FPE_STATE_BUFFER_SIZE`.
- Uses `estr_write` for runtime warnings when unsupported denormal behavior is requested.

## Integration Points
- This file is the AArch64-specific implementation of the generic libgfortran floating-point control hooks.
- The runtime uses `support_fpu_flag`, `support_fpu_trap`, and `support_fpu_underflow_control` here to decide which user-facing IEEE controls are actually available.
- The saved-state format must match the generic buffer contract used by higher-level save/restore code.

## Risks
- Denormal operand trapping is explicitly unsupported, so callers asking for it only receive a warning and reduced behavior.
- Underflow control support excludes binary128, as noted in `support_fpu_underflow_control`; callers that assume wider-kind support would be wrong on this backend.
- The implementation uses direct register builtins rather than libc wrappers, so it is tightly coupled to compiler support and AArch64 register semantics.

## Test/Build Signals
- `_Static_assert` ensures `struct fenv` fits inside `GFC_FPE_STATE_BUFFER_SIZE`.
- The code is entirely architecture-specialized through AArch64 builtins, so successful compilation is itself a strong build signal.
- There are no local tests; validation would primarily come from runtime trap, flag, rounding, and save-restore exercises on AArch64 targets.
