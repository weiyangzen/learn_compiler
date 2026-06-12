# Research: sources/linux/arch/x86/kernel/fpu/signal.c

## Purpose
This file handles saving x86 FPU/XSTATE into user signal frames and restoring it during `sigreturn`. It supports legacy x87 frames, FXSR frames with 32-bit compatibility headers, full XSAVE frames, and the metadata used to describe which extended features are present.

## Important APIs/data structures
- `check_xstate_in_sigframe()`: validates the software-reserved metadata in a user signal frame and falls back to FX-only semantics if needed.
- `copy_fpstate_to_sigframe()`: main save path for signal delivery.
- `restore_fpregs_from_user()` and `__fpu_restore_sig()`: restore paths for direct user-buffer restore and special IA32 FXSR handling.
- `fpu__restore_sig()`: top-level restore entry invoked by signal-return code.
- Frame-layout helpers `save_sw_bytes()`, `save_xstate_epilog()`, `fpu__alloc_mathframe()`, and `fpu__get_fpstate_size()`.

## Control flow
- On signal delivery, `copy_fpstate_to_sigframe()` validates userspace access, clears the XSAVE header if needed, restores current registers into hardware if lazily unloaded, tries to save directly to the user frame with pagefaults disabled, resolves writable faults by clearing the frame and retrying, and then appends the legacy header or xstate metadata epilog as required.
- On `sigreturn`, `fpu__restore_sig()` chooses the fast direct-restore path for normal frames or the compatibility path for IA32 FXSR frames with an extra FSAVE header.
- Restore logic validates xstate metadata, updates XFD state, restores user features directly from user memory, preserves supervisor states from the kernel buffer, and on compat paths merges the legacy x87 header back into the larger fxsave/xsave image before a safe restore.
- Any restore failure causes `fpu__clear_user_states()` so the task returns with clean user FPU state instead of corrupted registers.

## Dependencies
- FPU signal/regset/xstate helpers, signal-frame layout definitions, trap numbers, page-fault helpers, and local FPU ownership utilities.

## Integration points
- Called by x86 signal-delivery and sigreturn code.
- Shares uABI and low-level restore/save machinery with `regset.c`, `legacy.h`, and xstate helpers.
- Interacts with supervisor xstate preservation and `TIF_NEED_FPU_LOAD` semantics from `core.c`.

## Risks
- User-controlled signal frames are hostile input; every metadata field, feature mask, and MXCSR value must be validated carefully.
- The IA32 FXSR compatibility quirk is historically messy and easy to break because the legacy FP portion must be folded back in after copying the larger state.
- Direct restore from user memory is fast but must tolerate page faults and partially modified hardware state safely.

## Test/build signals
- High-signal tests include native and compat signal delivery/return, XSAVE-aware and legacy applications, malformed sigframe fuzzing, and supervisor-feature preservation across signal round trips.
- Runtime failures typically surface as `sigreturn` faults, silent FP corruption, or unexpected state clearing.
