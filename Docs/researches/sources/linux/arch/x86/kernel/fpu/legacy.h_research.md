# Research: sources/linux/arch/x86/kernel/fpu/legacy.h

## Purpose
This header wraps legacy x87/FXSR instructions used by the x86 FPU subsystem and provides fault-tolerant inline assembly helpers for reading or restoring user and kernel FPU state.

## Important APIs/data structures
- `ldmxcsr()`: writes the SSE control/status register.
- Macros `user_insn`, `kernel_insn_err`, and `kernel_insn`: structured inline-assembly templates with exception-table handling.
- User-frame helpers `fnsave_to_user_sigframe()`, `fxsave_to_user_sigframe()`, `fxrstor_from_user_sigframe()`, and `frstor_from_user_sigframe()`.
- Kernel restore/save helpers `fxrstor()`, `fxrstor_safe()`, `frstor()`, `frstor_safe()`, and `fxsave()`.
- `mxcsr_feature_mask`: external validity mask for MXCSR sanitization.

## Control flow
- Helpers choose 32-bit vs 64-bit instruction mnemonics where required.
- User-space variants wrap the instruction with `STAC/CLAC`, `might_fault()`, and extable entries that convert faults into return codes.
- Kernel variants either use a dedicated FPU-restore exception type or return an error register for safe probing/restoration.

## Dependencies
- x86 FPU type definitions and architecture exception-table macros.
- Supervisor/user access hardening primitives.

## Integration points
- Used by `core.c`, `signal.c`, and `regset.c` as the low-level bridge to legacy save/restore instructions.
- Encodes the contract for safe restoration from potentially bad user signal frames.

## Risks
- Inline assembly and extable behavior are architecture-critical; mistakes would turn bad user buffers into kernel crashes.
- Legacy and FXSR paths must remain correct even on systems where they are rarely exercised due to ubiquitous XSAVE.

## Test/build signals
- Validation comes indirectly through signal restore, ptrace regset writes, and legacy hardware or compatibility-mode execution.
- Architecture and configuration width affect the emitted instruction forms.
