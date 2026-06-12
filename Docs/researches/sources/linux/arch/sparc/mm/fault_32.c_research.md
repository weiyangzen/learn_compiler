# Research: sources/linux/arch/sparc/mm/fault_32.c

## Purpose
Implements SPARC32 page-fault and register-window fault handling. It resolves user faults through the MM subsystem, services vmalloc faults by borrowing kernel mappings, translates failures into signals, and handles spill/fill stack faults for register windows.

## Important APIs/Data Structures
- Main entry point: `do_sparc_fault`.
- Helper paths: `unhandled_fault`, `do_fault_siginfo`, `compute_si_addr`, `force_user_fault`, `window_overflow_fault`, `window_underflow_fault`, `window_ret_fault`.
- Uses `struct pt_regs`, `struct mm_struct`, `struct vm_area_struct`, and exception-table entries.
- Global knob: `show_unhandled_signals`.

## Control Flow
- `do_sparc_fault` normalizes text faults to `regs->pc`, routes kernel-vmalloc addresses to a page-table synchronization path, and rejects interrupt/no-MM cases into exception-table or fatal handling.
- For normal user faults it locks the mmap state, validates VMA presence and permissions, calls `handle_mm_fault`, handles retry/completion/error results, and converts failures into `SIGSEGV` or `SIGBUS`.
- Kernel faults consult the exception table and patch `pc/npc` to fixups when possible; otherwise they escalate to `unhandled_fault`.
- `force_user_fault` is a reduced helper used by register-window spill/fill handlers to pre-fault user stack slots before copying register windows.

## Dependencies
- Includes broad kernel MM, signal, perf, extable, and uaccess headers plus SPARC page/openprom/setup/trap headers.
- Relies on `lock_mm_and_find_vma`, `handle_mm_fault`, `search_exception_tables`, and SPARC effective-address helpers.

## Integration Points
- Central to SPARC32 trap handling and user signal delivery.
- Register-window helpers integrate with SPARC-specific calling/stack semantics, not just generic paging.
- Emits `PERF_COUNT_SW_PAGE_FAULTS` events for fault observability.

## Risks
- The kernel exception-table path assumes a valid fixup entry when taking certain non-user faults; bad assumptions here can crash hard.
- Window fault handlers must accurately pre-fault two stack regions around page boundaries, or register spill/fill can corrupt user-visible execution.

## Test/Build Signals
- Always built for SPARC32 via `fault_$(BITS).o`.
- Useful runtime signals include correct vmalloc fault repair, correct signal codes, and clean recovery from register-window overflow/underflow near page boundaries.
