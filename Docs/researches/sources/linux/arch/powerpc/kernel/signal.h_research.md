# Research: sources/linux/arch/powerpc/kernel/signal.h

## Purpose
This header defines the shared declarations and macro helpers used by PowerPC signal delivery/restore code. It centralizes the unsafe user-access loops for FPR/VSX/TM state and hides configuration differences behind common names.

## Important APIs/Data Structures
- Declarations for `get_sigframe()`, `handle_signal32()`, `handle_rt_signal32()`, `handle_rt_signal64()`, and `signal_fault()`.
- `__get_user_sigset()` and `unsafe_get_user_sigset()`: signal-mask copy helpers.
- FPR/VSX helper declarations and macro wrappers such as `unsafe_copy_fpr_to_user`, `unsafe_copy_vsx_to_user`, `unsafe_copy_ckfpr_to_user`, and their restore counterparts.
- Compile-time stubs for configurations without VSX, FPU register state, TM, or 64-bit signal handlers.

## Control Flow
- The header has no direct runtime path, but its macros expand into the inner save/restore loops used by signal-frame construction and restoration.
- Configuration branches choose whether the helpers are real per-register loops, bulk copies, or no-op stubs.

## Dependencies
- `task_struct` thread-state layout, ELF register constants, user-access primitives, and PowerPC configuration flags.

## Integration Points
- Included by `signal.c` and the architecture-specific signal handler implementations.
- The macros provide the per-feature save/restore vocabulary used when building `mcontext` and transactional contexts.

## Risks
- Macro-heavy interfaces are harder to audit, and some branches hardcode failure labels, which makes control flow brittle.
- Because feature-specific helpers compile away under some configs, certain ABI paths may receive less build-time coverage.

## Test/Build Signals
- The header mostly contributes compile-time behavior.
- Successful multi-config builds are the main signal that the declarations, stubs, and macros still match the surrounding signal implementation files.
