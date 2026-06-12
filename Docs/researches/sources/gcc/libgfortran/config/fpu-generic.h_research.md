# Research: sources/gcc/libgfortran/config/fpu-generic.h

## Purpose
This header is the fallback floating-point backend for targets that do not have a more specific implementation. Its role is not to emulate IEEE control, but to surface unsupported-feature warnings and provide safe stub behavior for the subset of FPU hooks expected by the runtime.

## Important APIs/Data Structures
- `set_fpu()` is the only function with visible runtime behavior beyond returning defaults. It prints warnings for each requested unsupported exception class in `options.fpe`.
- `set_fpu_trap_exceptions()` is an explicit no-op.
- `get_fpu_except_flags()`, `get_fpu_rounding_mode()`, and `get_fpu_underflow_mode()` all return `0`.
- `support_fpu_rounding_mode()` and `support_fpu_underflow_control()` return `0`, and the corresponding setters are empty.
- There are no local state structures, no saved-environment representation, and no trap/flag support-query helpers in this file.

## Control Flow
- `set_fpu()` checks each `GFC_FPE_*` bit individually and emits a warning string for every requested trap/flag class that the generic backend cannot support.
- Every other function is a leaf stub: trap setup does nothing, getters report no support/no flags, and setters silently ignore the request.

## Dependencies
- Depends on runtime globals/macros `options.fpe` and `GFC_FPE_*`.
- Uses `estr_write` for warning emission.
- Assumes the surrounding runtime only requires this reduced function set when the generic backend is selected.

## Integration Points
- This file is the terminal fallback when configure/platform logic cannot select `glibc`, `sysv`, `aarch64`, `387`, `aix`, or another specialized FPU backend.
- The runtime can still call these functions uniformly, but feature requests are intentionally degraded to warnings or no-ops.
- Because this header does not define state save/restore or support-query helpers such as `support_fpu_flag()`, other shared runtime code must either avoid those entry points in this configuration or provide them elsewhere.

## Risks
- The backend does not implement actual IEEE control. Any caller that assumes trap toggles, flag updates, or rounding requests took effect will be wrong unless it first checked support.
- Missing richer hooks in this file imply a tight contract with the build system and other runtime sources; if that contract changes, the generic backend could become incomplete.
- Returning `0` for getters conflates "unsupported" with "no flags set" or "default mode," so higher layers need support checks to interpret these values safely.

## Test/Build Signals
- There are no `_Static_assert`s, platform probes, or self-tests here.
- The primary build signal is negative selection: this file is used only when no target-specific backend is available.
- Runtime warning strings are the clearest operational signal that the generic backend was selected and a requested IEEE feature is unavailable.
