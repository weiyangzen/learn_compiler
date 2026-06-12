# Research: sources/linux/arch/sparc/mm/fault_64.c

## Purpose
Handles SPARC64 instruction and data TLB faults in both user and kernel mode. The file combines VMA lookup, stack growth, signal generation, exception-table fixups, instruction probing, and TSB management decisions after successful faults.

## Important APIs/Data Structures
- Main entry point: `do_sparc64_fault`.
- Helpers: `get_user_insn`, `get_fault_insn`, `do_kernel_fault`, `do_fault_siginfo`, `bad_kernel_pc`, `unhandled_fault`.
- Uses thread fault metadata such as `get_thread_fault_code()` and `current_thread_info()->fault_address`.
- Interacts with MM context fields like `tsb_block`, `hugetlb_pte_count`, and `thp_pte_count`.

## Control Flow
- The handler enters exception context, rejects kprobe-owned faults, validates 32-bit task address constraints, and checks kernel-PC sanity for privileged faults.
- It tries to avoid sleeping when the mmap lock is not immediately available in kernel mode by decoding the instruction early and taking the kernel-fault path.
- Normal processing finds or grows the VMA, infers writes from the faulting instruction on DTLB misses when needed, validates execute/write/read permissions, and delegates to `handle_mm_fault`.
- After successful faults, it may grow base or huge TSBs based on RSS thresholds; on failures it routes to `SIGSEGV`, `SIGBUS`, OOM handling, or exception-table fixups.
- Kernel fault handling contains special support for non-faulting loads and floating-point load/store quad cases before falling back to fixup-or-oops behavior.

## Dependencies
- Includes MM, extable, kprobes, context tracking, uaccess, and numerous SPARC MMU/TLB headers.
- Depends on SPARC-specific fault-code bits, ASI semantics, TSB growth helpers, and effective-address decoding helpers.

## Integration Points
- Core trap entry for SPARC64 page faults.
- Interacts with transparent huge pages and HugeTLB through `tsb_grow` and `hugetlb_setup`.
- Emits `PERF_COUNT_SW_PAGE_FAULTS` and cooperates with kprobes and context tracking.

## Risks
- Fault-type inference from instructions is architecture-specific and easy to get wrong for corner opcodes.
- The handler mixes fast-path locking constraints, privileged-mode fixups, and huge-page/TSB side effects, so regressions can appear as performance bugs, signal bugs, or hard crashes.

## Test/Build Signals
- Always built for SPARC64 via `fault_$(BITS).o`.
- High-value signals are correct privileged fixups, correct DTLB write inference, and stable TSB growth behavior under large-memory workloads.
