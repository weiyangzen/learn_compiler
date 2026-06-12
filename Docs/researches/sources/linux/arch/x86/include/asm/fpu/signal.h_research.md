# Research: sources/linux/arch/x86/include/asm/fpu/signal.h

## Purpose
Declares helpers for allocating signal-frame FPU storage, translating legacy FXSR layouts, copying FP state to signal frames, and restoring it from user context.

## Important APIs/Data Structures
- Exported or inline routines: `fpu__get_fpstate_size`, `copy_fpstate_to_sigframe`, `fpu__clear_user_states`, `fpu__restore_sig`, `restore_fpregs_from_fpstate`
- Key data structures: structs `task_struct`.
- Important macros/constants: `_ASM_X86_FPU_SIGNAL_H`

## Control Flow
Signal delivery allocates a math frame, chooses the exported fpstate size, copies task state out with the requested PKRU value, and later sigreturn restores register state from the saved `fpstate` image.

## Dependencies
- Direct includes: `<linux/compat.h>`, `<linux/user.h>`, `<asm/fpu/types.h>`.
- Build signal from the file itself: approximately 37 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by x86 signal-delivery and signal-return code, plus compat/IA32 paths that need legacy x87/FXSR translation.

## Risks
Signal-frame layout is user ABI. Size or translation mistakes can break signal delivery, corrupt userspace state, or create security bugs in sigreturn paths.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
