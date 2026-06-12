# Research: sources/linux/arch/loongarch/mm/fault.c

## Purpose
This file is the LoongArch page-fault handler. It classifies kernel versus user faults, performs VMA permission checks, invokes the generic MM fault resolver, and converts failures into SIGSEGV, SIGBUS, OOM handling, or kernel oopses.

## Important APIs/data structures
- `do_page_fault(struct pt_regs *regs, unsigned long write, unsigned long address)`: IRQ-entry wrapper.
- `__do_page_fault(...)`: main fault-resolution routine.
- `no_context(...)`: fatal kernel-fault path after fixup and KFENCE checks.
- `spurious_fault(...)`: checks kernel page tables for already-present mappings.
- `do_sigsegv()`, `do_sigbus()`, `do_out_of_memory()`: terminal handlers.
- Key structures: `struct pt_regs`, `struct mm_struct`, `struct vm_area_struct`.

## Control flow
- `do_page_fault()` enters irq context, conditionally reenables interrupts based on parent state, calls `__do_page_fault()`, then exits irq context.
- `__do_page_fault()` first gives kprobes a chance to consume the fault.
- Kernel-space addresses above `__UA_LIMIT` are not demand-populated here; kernel faults go to `no_context()`, user faults become `SIGSEGV`.
- If faults happen with no usable `mm` or with the fault handler disabled, the fault is signaled directly.
- For user faults, it tries the VMA lock fast path with `lock_vma_under_rcu()`, validates read/write/execute permissions, and calls `handle_mm_fault()`.
- On retry conditions it falls back to `lock_mm_and_find_vma()` and the traditional mmap-locked slow path.
- `VM_FAULT_ERROR` cases dispatch to OOM, SIGSEGV, or SIGBUS helpers.
- `no_context()` attempts `fixup_exception()` and `kfence_handle_page_fault()` before emitting an oops.

## Dependencies
- Generic MM fault machinery: `handle_mm_fault()`, `lock_vma_under_rcu()`, `lock_mm_and_find_vma()`, `fault_signal_pending()`.
- LoongArch helpers: `exception_era(regs)`, `read_csr_excode()`, `user_mode(regs)`.
- Kernel diagnostics and special subsystems: kprobes, KFENCE, perf software events, ratelimits.

## Integration points
- Assembly TLB handlers in `mm/tlbex.S` branch here for load/store/modify faults.
- Exception-table fixups from `mm/extable.c` can convert kernel faults into resumable events.
- User-visible signal state is written into `current->thread`.
- Uses generic Linux VMA locking and fault accounting, so behavior aligns with common MM infrastructure.

## Risks
- Permission checks split instruction fetch from data read behavior by comparing `address` to `exception_era(regs)`; errors here would misclassify execute faults.
- The kernel-space shortcut intentionally avoids locking, so it depends on the init page tables being coherent.
- Severe kernel faults still end in `die("Oops", regs)`, so missing fixups are high impact.

## Test/build signals
- Runtime signals: correct SIGSEGV/SIGBUS delivery, page-fault perf counters, and absence of recursive-fault lockups.
- Diagnostic signal: `show_unhandled_signals` logging prints faulting address, `era`, and return address for invalid user accesses.
