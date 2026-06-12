# Research: sources/linux/arch/s390/kernel/entry.S

## Purpose
Implements the s390 low-level entry layer for context switching, syscalls, program checks, external and I/O interrupts, machine checks, restart interrupts, and early fault handling before control reaches C code.

## Important APIs/Data Structures
- `__switch_to_asm`: saves/restores task state around scheduler context switches and updates lowcore task/stack pointers.
- `system_call`, `pgm_check_handler`, `ext_int_handler`, `io_int_handler`, `mcck_int_handler`, `restart_int_handler`, `early_pgm_check_handler`: the architecture entry symbols declared in `entry.h`.
- KVM/SIE path: `__sie64a` and `sie_exit` manage guest entry/exit with branch-prediction isolation handling.
- Lowcore fields such as `__LC_KERNEL_STACK`, `__LC_CURRENT`, `__LC_*_OLD_PSW`, timer save areas, and interrupt metadata are the central data interface.
- Macros like `CHECK_VMAP_STACK`, `INT_HANDLER`, `BPON/BPOFF/BPENTER/BPEXIT`, and `LPSWEY` encapsulate hardware-specific sequencing.

## Control Flow
- `system_call` saves caller registers into a `pt_regs` frame on the kernel stack, clears user-controlled registers for speculation safety, calls `__do_syscall`, then restores the return PSW.
- `pgm_check_handler` distinguishes user faults, kernel faults, and KVM guest exits, builds a `pt_regs`, and dispatches into `__do_pgm_check`; special handling routes single-stepped syscalls back into the syscall entry path.
- `INT_HANDLER` expands into both external and I/O interrupt handlers: save state, switch stacks if needed, sanitize registers, call `do_ext_irq` or `do_io_irq`, then restore PSW/registers.
- `mcck_int_handler` validates machine-check save areas, handles guest-vs-host context, builds a machine-check stack frame, calls `s390_do_machine_check`, or enters a stop-the-world panic loop on unrecoverable corruption.
- `restart_int_handler` turns DAT on, reconstructs a stack frame on the restart stack, and invokes the restart callback recorded in lowcore.
- `stack_invalid` is the fail-safe path when the synchronous or asynchronous kernel stack is inconsistent; it switches to the no-DAT panic stack and jumps to `kernel_stack_invalid`.

## Dependencies
- Depends heavily on lowcore layout and offsets from `asm/asm-offsets.h`.
- Calls into C handlers declared in `entry.h`, including syscall, exception, IRQ, restart, and machine-check handlers.
- Uses alternative instruction patching, speculative execution control helpers, and KVM/SIE support macros.
- Shares register-save and frame-layout contracts with `mcount.S`, kprobes, and the generic `pt_regs` definition.

## Integration Points
- This file is the bridge between hardware interruption state and C-level handlers in `irq.c`, `nmi.c`, syscall code, and scheduler code.
- KVM integrates through `__sie64a`/`sie_exit`, thread flags, and SIE control blocks.
- Idle accounting, branch prediction controls, stackleak erasure, and BEAR save/restore are all wired in at entry/exit boundaries here.

## Risks
- The code is tightly coupled to exact lowcore offsets, PSW semantics, and register-save layouts; drift in any of those contracts is catastrophic.
- Speculation-safety depends on explicit register clearing and branch-prediction toggles happening in the right order.
- Stack selection bugs can turn recoverable faults into unrecoverable panics, especially around async, machine-check, or restart stacks.
- Guest/host transitions in the SIE paths are sensitive to races and to exact placement of labels such as `.Lsie_entry` and `.Lsie_leave`.

## Test/Build Signals
- Build signal comes from architecture assembly linkage: the symbols declared in `entry.h` must match, and `asm-offsets` generation must stay consistent.
- Functional confidence comes from broad system behaviors: syscall entry/exit, interrupt delivery, KVM guest exits, crash handling, and CPU restart handling all pass through here.
- There are no local unit tests; regressions typically appear as boot failures, impossible backtraces, interrupt storms, or silent state corruption.
