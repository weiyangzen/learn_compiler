# Research: sources/linux/arch/x86/include/asm/fpu/api.h

## Purpose
Declares the main x86 kernel and task FPU-management API: entering kernel FPU sections, locking and loading fpregs, xfeature queries, task-state cleanup, guest-state helpers, and user-facing xstate control.

## Important APIs/Data Structures
- Exported or inline routines: `kernel_fpu_begin_mask`, `kernel_fpu_end`, `irq_fpu_usable`, `fpregs_mark_activate`, `fpregs_lock_and_load`, `fpregs_assert_state_consistent`, `switch_fpu_return`, `cpu_has_xfeatures`, `fpu__exception_code`, `fpu_sync_fpstate`, `fpu_reset_from_exception_fixup`, `fpu__init_cpu` (plus 17 more in the file)
- Important macros/constants: `_ASM_X86_FPU_API_H`, `KFPU_387`, `KFPU_MXCSR`

## Control Flow
Typical flow is `kernel_fpu_begin[_mask]()` to enter a protected kernel-FPU section, `fpregs_lock_and_load()` when direct register/state edits are needed, and `kernel_fpu_end()` or `fpregs_unlock()` to hand control back; other declarations cover boot init, trap recovery, and guest-state transitions.

## Dependencies
- Direct includes: `<linux/bottom_half.h>`, `<asm/fpu/types.h>`.
- Build signal from the file itself: approximately 180 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by scheduler code, trap handlers, signal delivery, exec/fork cleanup, KVM guest-FPU management, and prctl-driven xstate control.

## Risks
This header defines contracts around preemption, bottom halves, lazy restore, and guest/user state ownership. Misusing the API can corrupt task FPU state or create hard-to-reproduce scheduler races.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
