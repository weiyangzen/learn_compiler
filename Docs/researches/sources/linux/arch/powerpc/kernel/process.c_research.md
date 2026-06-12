# Research: sources/linux/arch/powerpc/kernel/process.c

## Purpose
This is the main PowerPC task/thread management file. It owns lazy save/restore of FP/Altivec/VSX/SPE state, transactional memory context switching, hardware breakpoint switching, thread creation/exec setup, register dump helpers, stack walking, process control prctls, and architecture-specific portions of `__switch_to()`.

## Important APIs/Data Structures
- MSR/facility helpers:
  - `msr_check_and_set()`
  - `__msr_check_and_clear()`
  - `strict_msr_control`
- Facility state management:
  - `giveup_fpu()`, `flush_fp_to_thread()`, `enable_kernel_fp()`
  - `giveup_altivec()`, `flush_altivec_to_thread()`, `enable_kernel_altivec()`
  - `flush_vsx_to_thread()`, `enable_kernel_vsx()`
  - `giveup_spe()`, `flush_spe_to_thread()`, `enable_kernel_spe()`
  - `giveup_all()`, `flush_all_to_thread()`, `restore_math()`
- TM support:
  - `tm_reclaim_current()`, `tm_reclaim_task()`, `tm_recheckpoint()`, `restore_tm_state()`
- Breakpoint/debug support:
  - `do_break()`
  - `switch_booke_debug_regs()` / `switch_hw_breakpoint()`
  - `__set_breakpoint()`, `ppc_breakpoint_available()`
- Context switch path:
  - `save_sprs()`, `restore_sprs()`
  - `__switch_to()`
- Process lifecycle:
  - `arch_dup_task_struct()`
  - `copy_thread()`
  - `start_thread()`
  - `flush_thread()`
  - `arch_setup_new_exec()`
- prctl helpers:
  - `set_fpexc_mode()`, `get_fpexc_mode()`
  - `set_endian()`, `get_endian()`
  - `set_unalign_ctl()`, `get_unalign_ctl()`
- Diagnostics:
  - `show_regs()`, `show_stack()`, `show_user_instructions()`, `__get_wchan()`

## Control Flow
- Early boot initializes optional strict MSR control via `early_param`, and computes `msr_all_available` from configured hardware facilities.
- Facility save/restore is mostly lazy:
  - `giveup_*()` saves the current user's register file into `thread_struct`, clears the relevant MSR bits in saved pt_regs, and handles TM restore bookkeeping.
  - `enable_kernel_*()` temporarily turns on kernel access to a facility and saves away any live user state if needed.
  - `restore_math()` runs on exception exit for Book3S/64, deciding which facilities must be reloaded into CPU state based on user MSR bits and per-thread `load_*` markers.
- TM handling layers on top of that:
  - `tm_reclaim_task()` saves checkpointed state and TM SPRs for the outgoing task
  - `tm_recheckpoint_new_task()` rebuilds checkpointed state for the incoming task and forces later lazy facility reloads.
- `__switch_to()` performs the architecture switch sequence:
  - optional copy/paste buffer abort on some PPC64 MMU configurations
  - switch debug/breakpoint hardware
  - save SPRs and facility state for `prev`
  - process TM handoff
  - restore per-thread SPRs for `new`
  - call low-level `_switch()`
  - on Book3S/64, call `restore_math()` for the new current task.
- `arch_dup_task_struct()` flushes all lazy state from the source task, forces TM state into memory, copies the task_struct, and clears EBB state in the clone.
- `copy_thread()` constructs the initial stack/switch frames for either a kernel thread or user thread, copies pt_regs when cloning user threads, clears FP/VEC/VSX bits in the child MSR to force lazy restore, and seeds thread-specific architectural state.
- `start_thread()` resets register state for `exec`, chooses 32-bit vs 64-bit user MSR, handles ELFv1/ELFv2 entry conventions on PPC64, clears/initializes thread facility state, and randomizes `HASHKEYR` when needed.
- Debugging helpers walk stacks conservatively using `validate_sp*()` against task, irq, and emergency stacks, printing register frames and call traces while handling interrupt frames specially.

## Dependencies
- Scheduler/task core, ptrace, livepatch, KVM, hw-breakpoint, kprobes, and signal machinery.
- PowerPC-specific subsystems:
  - MMU mode helpers (`radix_enabled`, hash MMU helpers)
  - TM helpers/SPR accessors
  - debug register and breakpoint backends
  - per-CPU PACA/thread-info state
  - ELF ABI helpers and KUAP/KUEP facilities.

## Integration Points
- Exception exit path relies on `restore_math()` and `restore_tm_state()`.
- Low-level assembly `_switch()` and return trampolines (`ret_from_fork`, `ret_from_kernel_user_thread`, etc.) depend on the exact stack frame layout built here.
- KVM calls `kvmppc_save_user_regs()` and `kvmppc_save_current_sprs()`.
- User-space prctl interfaces for FP exception mode, endianness, and unaligned-access control terminate here.
- Debuggers and crash diagnostics consume `show_regs()`, `show_stack()`, breakpoint logic, and `__get_wchan()`.

## Risks
- This file coordinates many lazy-save invariants across facilities; mistakes tend to become silent register corruption rather than immediate crashes.
- TM paths are especially fragile because they juggle live and checkpointed register files plus TM SPRs, with interrupt disabling requirements around recheckpoint.
- `copy_thread()` and `start_thread()` are ABI-sensitive; small layout or MSR mistakes break fork/clone/exec semantics in hard-to-debug ways.
- Stack-walking and register-dump code intentionally tolerates partial corruption; incorrect validation could either leak garbage or stop useful diagnostics.

## Test/Build Signals
- Build signals: many exported symbols, `early_param`, `early_initcall`, and heavy `#ifdef` partitioning by PPC features/configs.
- Runtime signals:
  - context-switch stress under FP/VMX/VSX/SPE workloads
  - fork/clone/exec coverage for PPC32, PPC64 ELFv1, and ELFv2
  - transactional memory enable/disable and signal/exception interactions
  - hardware breakpoint/watchpoint tests
  - crash diagnostics showing sensible `show_regs()` and stack traces.
