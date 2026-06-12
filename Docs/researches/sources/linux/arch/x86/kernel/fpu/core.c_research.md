# Research: sources/linux/arch/x86/kernel/fpu/core.c

## Purpose
This file is the center of the x86 FPU state machine. It manages save/restore of architectural FP/XSTATE, kernel-mode FPU borrowing, task cloning and reset, guest/KVM FPU swapping, ownership tracking, XFD handling, and user-return restore.

## Important APIs/data structures
- Global configuration objects `fpu_kernel_cfg`, `fpu_user_cfg`, `guest_default_cfg`, and `init_fpstate`.
- Per-CPU state `kernel_fpu_allowed`, `fpu_fpregs_owner_ctx`, and on x86-64 `xfd_state`.
- Core save/restore APIs `save_fpregs_to_fpstate()`, `restore_fpregs_from_fpstate()`, and `fpu_sync_fpstate()`.
- Kernel borrowing API `kernel_fpu_begin_mask()` / `kernel_fpu_end()`.
- Task lifecycle helpers `fpstate_reset()`, `fpu_clone()`, `fpu__drop()`, `fpu__clear_user_states()`, `fpu_flush_thread()`, and `switch_fpu_return()`.
- KVM-facing helpers such as `fpu_alloc_guest_fpstate()`, `fpu_swap_kvm_fpstate()`, and guest XFD/uABI copy helpers.

## Control flow
- Save/restore paths choose among XSAVE, FXSAVE/FXRSTOR, and legacy FSAVE/FRSTOR, with extra handling for AMD FXSAVE leak bugs and dynamic-feature XFD state.
- Kernel FPU borrowing disables preemption via `fpregs_lock()` when needed, ensures the current task's state is saved to memory, invalidates ownership metadata, and initializes control registers for kernel use before restoring `kernel_fpu_allowed` on exit.
- Task setup resets per-task default and guest permissions, clones current state on fork, optionally inherits dynamic permissions, clears caller-saved dynamic features, and updates CET shadow-stack state when requested.
- User-return handling restores registers lazily via `switch_fpu_return()`, while explicit reset paths rebuild init state in memory and/or registers.
- KVM support can allocate detached guest fpstates, swap them into the live hardware context on VM entry/exit, synchronize XFD, and translate guest buffers to/from the kernel/user ABI.

## Dependencies
- FPU public APIs, scheduler hooks, signal/regset headers, xstate helpers, pkeys, traps, and optional KVM support.
- Local headers `context.h`, `internal.h`, `legacy.h`, and `xstate.h`.

## Integration points
- Sits on the boundary between low-level xstate instructions, task switching, signal delivery, ptrace/core dumps, and KVM guest state management.
- Exports multiple symbols to generic kernel code and KVM.
- Coordinates with thread flags like `TIF_NEED_FPU_LOAD`, per-task PKRU, CET state, and XFD-managed dynamic feature allocation.

## Risks
- This file carries most of the architectural state-consistency burden; subtle ownership or XFD mistakes can corrupt user or guest state across context switches.
- Guest confidential-state handling deliberately diverges from normal restore rules, which raises maintenance risk.
- Dynamic xstate permissions and clone inheritance create cross-thread synchronization edges through `siglock`.

## Test/build signals
- Strong coverage requires context-switch stress, ptrace/core-dump access, signal save/restore, PKRU/CET/XFD scenarios, and KVM guest FP state transitions.
- `CONFIG_X86_DEBUG_FPU` and FPU tracepoints provide valuable runtime assertions and observability.
