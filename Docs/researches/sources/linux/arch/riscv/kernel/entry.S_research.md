# Research: sources/linux/arch/riscv/kernel/entry.S

## Purpose
Implements the core RISC-V trap entry/return path, context switching glue, fork return stubs, IRQ-stack switching, and exception vector table.

## Important APIs/Data Structures
- Main trap entry `handle_exception`.
- Return path `ret_from_exception`.
- Overflow handler `handle_kernel_stack_overflow`.
- Fork stubs `ret_from_fork_kernel_asm` and `ret_from_fork_user_asm`.
- IRQ stack helper `call_on_irq_stack`.
- Context switch primitive `__switch_to`.
- Macros `new_vmalloc_check`, `save_userssp`, and `restore_userssp`.
- Exception vector table `excp_vect_table` plus `__user_rt_sigreturn` data stub.
- Saves/restores `pt_regs` using `asm-offsets.h` constants and task `thread_info` fields.

## Control Flow
On trap entry, `handle_exception` swaps thread pointers through `CSR_SCRATCH` to distinguish user versus kernel origin. Kernel-origin faults optionally retry after `new_vmalloc` invalidation handling on 64-bit kernels. The path then builds a `pt_regs` frame, disables user memory/FPU/vector state, snapshots CSRs, reloads the kernel global pointer, updates shadow call stack state, optionally notifies preemptive vector nesting code, and dispatches either to `do_irq` for interrupt causes or to a function selected from `excp_vect_table` for synchronous exceptions. `ret_from_exception` decides whether the return target is user or kernel mode, performs task work such as stack erasure and shadow-stack restore as needed, clears dangling reservations, restores register state, and executes `sret`/`mret`. The same return path is reused by fork-return stubs. `call_on_irq_stack` and `__switch_to` provide separate control paths for softirq/IRQ execution and task context switching.

## Dependencies
Depends on low-level CSR definitions, task/thread offsets, alternative patch macros, shadow call stack helpers, vector preemption hooks from `kernel_mode_vector.c`, IRQ stack support, trap handlers in generic/arch C code, and ftrace/kprobe safety annotations.

## Integration Points
This is the architectural hub for interrupts, exceptions, syscall traps, signal return stubs, context switching, vector preemption bookkeeping, VMAP stack overflow handling, and per-task shadow stack state. Many files in this subset consume data layouts or helper semantics established here.

## Risks
- Minor offset or CSR-order mistakes break the entire trap/return ABI.
- `new_vmalloc_check` is subtle and 64-bit specific; regressions can create hard-to-debug page faults or lost retries.
- User CFI shadow-stack save/restore and preemptive vector nesting add extra state transitions that must stay synchronized with feature enablement.

## Test/Build Signals
- Rich config branching across `CONFIG_64BIT`, `CONFIG_VMAP_STACK`, `CONFIG_IRQ_STACKS`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_RISCV_USER_CFI`, and preemptive vector support.
- Runtime signals include reliable exception dispatch, context switching, IRQ handling, and successful returns to userspace.
