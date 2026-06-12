# Research: sources/linux/arch/m68k/mm/fault.c

## Purpose
This file implements m68k page-fault handling and signal delivery for MMU-based systems.

## Important APIs/Data Structures
The public functions are `send_fault_sig(struct pt_regs *regs)` and `do_page_fault(struct pt_regs *regs, unsigned long address, unsigned long error_code)`. Important kernel structures used are `current->thread` fault fields, `struct mm_struct`, `struct vm_area_struct`, `vm_fault_t`, and the saved trap frame `struct pt_regs`.

## Control Flow
`do_page_fault()` starts by rejecting faults in contexts where page fault handling is unsafe, such as interrupt-disabled/fault-handler-disabled sections or missing `current->mm`. For user faults it marks `FAULT_FLAG_USER`, emits a perf software event, and acquires the mmap read lock. It locates the containing VMA, optionally expands a grow-down stack, checks access permissions against the `error_code`, and then calls `handle_mm_fault()`. Afterwards it handles retry, completed, OOM, SIGBUS, and SIGSEGV outcomes, updating `current->thread.signo`, `.code`, and `.faddr` appropriately. `send_fault_sig()` then either delivers a user signal with `force_sig_fault()` or, for kernel faults, tries `fixup_exception()` before printing an oops message and killing the current task.

## Dependencies
Dependencies are generic Linux MM fault helpers, signal APIs, perf fault accounting, trap helpers such as `user_mode()` and `rdusp()`, and the architecture-specific `die_if_kernel()` fallback.

## Integration Points
This file is part of the m68k exception path and is declared in `fault.h`. It feeds into generic VM fault resolution, architecture fixup tables, kernel oops handling, and user signal delivery.

## Risks
Page-fault handling is a high-stakes path where subtle mistakes can deadlock on mmap locks, misclassify stack growth, or kill the kernel instead of delivering a recoverable signal. The code carries architecture-specific assumptions such as the `address + 256 < rdusp()` stack check and interpretation of the low two `error_code` bits. Kernel-fault fallback is intentionally fatal if fixups do not apply.

## Test/Build Signals
Build signal: successful linkage against generic MM and trap helpers. Runtime signals include correct SIGSEGV/SIGBUS delivery to user processes, functioning demand paging and stack growth, proper retry behavior, and correct kernel oops output for unfixable kernel faults.
